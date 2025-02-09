## Bean Factory Vs Application Context

The **BeanFactory** provides an advanced configuration mechanism capable of managing beans (objects) of any nature, using potentially any kind of storage facility. The **ApplicationContext** builds on top of the BeanFactory (it's a subclass) and adds other functionality such as easier integration with Springs AOP features and few more.

One of Impl for BeanFactory is XmlBeanFactory and a xml file which contains beans definitions supplied as input file. 

Each bean definition is represented by the real interface org.springframework.beans.factory.config.BeanDefinition.

**Note**: BeanFactory can also allow to register existing bean objects that have been created outside the factory (by custom code). **DefaultListableBeanFactory** supports this through the registerSingleton method, as defined by the org.springframework.beans.factory.config.**ConfigurableBeanFactory** interface. 

Beans can be created by bean factory in following ways:
1) Constructor
    ** <bean id="exampleBean" class="examples.ExampleBean"/> **

2) Via Static Factory method, where you can point to particular static method to create a bean.
    **<bean id="exampleBean" class="examples.ExampleBean2" factory-method="createInstance"/>**

3) Via instance Factory method where you can point to particular method of a instance to create a bean.
    **<bean id="exampleBean" factory-bean="myFactoryBean" factory-method="createInstance"/>**
