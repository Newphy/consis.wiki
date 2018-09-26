# CONSIS
consis是针对分布式环境中存在的分布式事务问题做出的一种解决方案组件，采用可靠消息的方式。

## 实现原理
![设计图片](images/struc.png)

## 特点
* 基于可靠消息方案实现
* 支持所有符合JMS1.1规范协议的消息队列
* 使用简单，对使用者透明
* 支持发送和执行两级别确认
* 重试机制可定义
* 可定制扩展

## 交易系统使用配置
```
<!-- MQ配置 -->
<bean id=“connectionFactory”
        class="org.apache.activemq.spring.ActiveMQConnectionFactory">
      <property name="userName" value="${jms.activemq.username}" />
      <property name="password" value="${jms.activemq.password}" />
      <property name="brokerURL" value="${jms.activemq.server}" />
</bean>

<bean id="consistencyApiConfigurer"
       class="cn.newphy.consis.api.ConsistencyApiConfigurer">
      <!-- 扫描接口路径 -->
      <property name="basePackage" value="cn.newphy.trade" />
      <property name="consistencyHandlerName" value="consistencyHandler" />
</bean>

<bean id="consistencyHandler“
       class="cn.newphy.consis.mq.MQConsistencyHandler">
     <property name="dataSource" ref="dataSource" />
     <property name="connectionFactory" ref="connectionFactory" />
     <!-- 接收确认消息destination -->
     <property name="confirmDestination" value="TRADE.CONFIRM" />
</bean>
```

## 积分通知接口定义
```
import cn.newphy.consis.ConfirmLevel;
import cn.newphy.consis.api.Consistency;
import cn.newphy.consis.api.ConsistencyApi;

public interface BonusNotify extends ConsistencyApi {

	/**
	 * 通知积分结果
	 * @param collectResult
	 */
	@Consistency(value="BONUS.bonusResult", confirmLevel=ConfirmLevel.EXECUTED)
	void notifyBonus(Bonus bonus);

}
```
## 交易系统使用接口
```
public class TradeServiceImpl implements TradeService {

    @Autowired
    private BonusNotify bonusNotify;
    @Autowired
    private OrderDao orderDao;

    @Transactional
    @Override
    public void addOrder(Order order) {
        // 保存订单
        orderDao.save(order);

		// 积分奖励
        Bonus bonus = new Bonus();
	bonus.setUserId(order.getUserId);
        bonus.setPointByOrderAmount(order.getAmount());
        bonusNotify.notifyBonus(bonus);
   }
}
```

## 积分系统spring配置
```
 <bean id="connectionFactory" class="org.apache.activemq.spring.ActiveMQConnectionFactory">
     <property name="brokerURL" value="${jms.activemq.server}" />
     <property name="userName" value="${jms.activemq.username}" />
     <property name="password" value="${jms.activemq.password}" />
</bean>

<bean id="consistencyInvokerConfigurer"       
        class="cn.newphy.consis.api.ConsistencyInvokerConfigurer" >
      <property name="invokerRegistrar">
           <bean class="cn.newphy.consis.mq.MQConsistencyInvokerRegistrar">
                <property name="connectionFactory" ref="connectionFactory" />
           </bean>
      </property>
 </bean>

```

## 积分系统通知接收
```
@Component
@ConsistencyComponent
public class BonusNotifyImpl implements BonusNotify{
    private Logger logger = LoggerFactory.getLogger(this.getClass());

    @Autowired
    private BonusService bonusService;

    @Override
    public void notifyBonus(Bonus bonus) {
        logger.info("~~~ 收到积分通知, bonus={} ~~~", bonus);
        bonusService.addBonus(bonus);
    }
}
```

## 流程序列图
![序列图](images/seq2.png)
