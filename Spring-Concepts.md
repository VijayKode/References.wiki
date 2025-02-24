## Bean Factory Vs Application Context

The **BeanFactory** provides an advanced configuration mechanism capable of managing beans (objects) of any nature, using potentially any kind of storage facility. The **ApplicationContext** builds on top of the BeanFactory (it's a subclass) and adds other functionality such as easier integration with Springs AOP features and few more.

**BeanFactory:** Resolves dependencies as lately as possible, means no issues at the time of preparing bean factory, but issues can occur later once bean is requested.
**Application context:** Load dependencies asap, gives the visibility of misconfigurations at the time of preparing Application Context but at the cost of upfront time and memory.

One of Impl for BeanFactory is XmlBeanFactory and a xml file which contains beans definitions supplied as input file. 

Each bean definition is represented by the real interface org.springframework.beans.factory.config.BeanDefinition.

**Note**: BeanFactory can also allow to register existing bean objects that have been created outside the factory (by custom code). **DefaultListableBeanFactory** supports this through the registerSingleton method, as defined by the org.springframework.beans.factory.config.**ConfigurableBeanFactory** interface. 

Beans can be created by bean factory in following ways:
1) Constructor
    (bean id="exampleBean" class="examples.ExampleBean"/) 

2) Via Static Factory method, where you can point to particular static method to create a bean.
    (bean id="exampleBean" class="examples.ExampleBean2" factory-method="createInstance"/)

3) Via instance Factory method where you can point to particular method of a instance to create a bean.
    (bean id="exampleBean" factory-bean="myFactoryBean" factory-method="createInstance"/)


## Singleton and Prototype:

* Singleton - only single shared among is maintained and managed, By default every bean is singleton
* Prototype - just like new operator, not at all managed by spring.

**What if a singleton bean has a dependency of non-singleton or prototype?**
Even though singleton has prototype dependency, singleton object has only one opportunity to set its properties.

Is there any way to modify beans once created?
By Interacting with ApplicationContext or BeanFactory, BeanPostProcessors


## Dependency Injection (Inversion of control): Bean itself looks at its dependencies and need not to be aware of how they were prepared.
**Setter based:** Spring generally suggest this approach, because many times we don't need every property to be initialized.
**Constructor based:** Used when you don't want to create objects with invalid state.







