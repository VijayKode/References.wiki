## Bean Factory Vs Application Context

The **BeanFactory** provides an advanced configuration mechanism capable of managing beans (objects) of any nature, using potentially any kind of storage facility. The **ApplicationContext** builds on top of the BeanFactory (it's a subclass) and adds other functionality such as easier integration with Springs AOP features and few more.

**BeanFactory:** Resolves dependencies as lately as possible, means no issues at the time of preparing bean factory, but issues can occur later once bean is requested.
**Application context:** Load dependencies asap, gives the visibility of misconfigurations at the time of preparing Application Context but at the cost of upfront time and memory.

**Spring boot by default chooses ApplicationContext**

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

By Interacting with ApplicationContext or BeanFactory, BeanPostProcessors, LookupMethod( container ability to override an abstract method to inject beans, mostly used when u request a singleton bean and u want to get new prototype instance which is a dependency of singleton bean.)


## Dependency Injection (Inversion of control): 

Bean itself looks at its dependencies and need not to be aware of how they were prepared.

**Setter based:** Spring generally suggest this approach, because many times we don't need every property to be initialized.

**Constructor based:** Used when you don't want to create objects with invalid state.

## Autowiring modes:

**No** --> User needs to prepare objects

**byName** --> we can have multiple beans of same type with different names, By Using Qualifiers we can specify diff names.

**byType** --> we can have exactly one type, if more than one and no primary beans mentioned, a fatal error will thrown.

**Constructor** --> same as byType.

**autodetect** --> Chooses constructor or byType through introspection of the bean class. If a default constructor is found, byType gets applied.

***

When you have two beans of the same type, with different names and you are not using the @Qualifier annotation in your client code, Spring will face an ambiguity in deciding which bean to inject. This is because there are multiple candidates of the same type, and none is specified to be preferred via the @Qualifier annotation or designated as @Primary.

If none of the beans are marked as @Primary, Spring will not be able to automatically resolve the dependency injection by type alone, and will throw an exception such as **NoUniqueBeanDefinitionException** indicating that more than one bean of the required type is defined.

How autowire works?

**By Type:** Spring searches the application context for a bean that matches the expected type of the @Autowired element.

* If exactly one bean of the target type exists, Spring injects that bean.
* If more than one bean of that type exists, then Spring tries to target a bean by name if the name matches.

***

## LifeCycle Interfaces:

Spring provides several marker interfaces to change the behavior of your bean in the BeanFactory. They include **InitializingBean** and **DisposableBean**. Implementing these interfaces will result in the BeanFactory calling **afterPropertiesSet()** for the former and **destroy()** for the latter to allow the bean to perform certain actions upon initialization and destruction.

Internally, Spring uses **BeanPostProcessors** to process any marker interfaces it can find and call the appropriate methods.

<img width="322" alt="image" src="https://github.com/user-attachments/assets/817b5ca8-7bf7-47e0-8d22-81b380a3b6b4" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/f15056a1-97d4-4294-a8d6-e5dcfe06cd0b" />

**Important note:** when deploying a bean in the prototype mode, the lifecycle of the bean changes slightly. By definition, Spring cannot manage the complete lifecycle of a non-singleton/prototype bean, since after it is created, it is given to the client and the container does not keep track of it at all any longer. You can think of Spring's role when talking about a non-singleton/prototype bean as a replacement for the 'new' operator. Any lifecycle aspects past that point have to be handled by the client.

**If a prototype object is implementing lifecycle interfaces, does bean factory calls lifecycle methods?**

BeanFactory does call initializing methods and other callbacks before returning to caller and later it wont manages lifecycle and hence it does not call destroy method or custom destroy method, it is caller responsibility to manage the bean.

## BeanFactoryAware(I):

*Aware interfaces are there to make components self-aware about themselves in Spring framework.

A class which implements the **BeanFactoryAware** interface is provided with a reference to the BeanFactory that created it.  Primarily this would consist of programmatic retrieval of other beans. It should generally be avoided, since it couples the code to Spring, and does not follow the Inversion of Control style, where collaborators are provided to beans as properties.

<img width="410" alt="image" src="https://github.com/user-attachments/assets/9d82c882-2c54-448b-be99-b7cd6dd490d6" />


## BeanNameAware

If a bean implements the org.springframework.beans.factory.BeanNameAware interface and is deployed in a BeanFactory, the BeanFactory will call the bean through this interface **to inform the bean of the id** it was deployed under. The callback will be Invoked after population of normal bean properties but **before** an init callback like InitializingBean's afterPropertiesSet or a custom init-method.

## BeanFactory (Interface):
A **BeanFactory** is essentially nothing more than the interface for an advanced factory capable of maintaining a registry of different beans and their dependencies.

The BeanFactory interface has only five methods for clients to call:

* boolean containsBean(String)
* Object getBean(String)
* Object getBean(String,Class)
* boolean isSingleton(String)
* String[] getAliases(String)

## Customizing beans with BeanPostProcessors

A bean post-processor is a java class which implements the **BeanPostProcessor** interface, which consists of two callback methods. When such a class is registered as a post-processor with the BeanFactory, for each bean instance that is created by the BeanFactory, the post-processor will get a callback from the BeanFactory before any initialization methods (**afterPropertiesSet** and any declared **init** method) are called, and also afterwords.

postProcessBeforeInitialization(Object bean, String beanName); 

postProcessAfterInitialization(Object bean, String beanName);

## Introduction to the ApplicationContext:

* BeanFactory --> is More onto framework oriented style.
* ApplicationContext -> is More onto declarative style.

ApplicationContext is an interface present in context package, ApplicationContext extends BeanFactory by adding few feature like

**MessageSource** --> For internationalisation, ApplicationContext extends MessageSource interface. it can load message from properties file in a specific locale, how messages are defined.

**Propagating Events** --> By Using ApplicationEvent and ApplicationListener interfaces. ApplicationContext can propagate events to all beans those implements ApplicationListener. The default events include:

**ContextRefreshedEvent** -->	Event published when the ApplicationContext is initialized or refreshed. Initialized here means that all beans are loaded, singletons are pre-instantiated and the ApplicationContext is ready for use

**ContextClosedEvent** --> Event published when the ApplicationContext is closed, using the close() method on the ApplicationContext. Closed here means that singletons are destroyed

**RequestHandledEvent** --> A web-specific event telling all beans that a HTTP request has been serviced (i.e. this will be published after the request has been finished). _Note that this event is only applicable for web applications using Spring's DispatcherServlet._

_Note: CustomEvents can also be defined, but those should be published manually by using ApplicationPublisher interface._

<img width="313" alt="image" src="https://github.com/user-attachments/assets/cec450b3-bc09-4d01-9d7b-cd6aafd43de0" />
<img width="359" alt="image" src="https://github.com/user-attachments/assets/d54c2c57-51ab-4307-987d-17292e3b15f4" />
<img width="440" alt="image" src="https://github.com/user-attachments/assets/d6349463-13a1-46e1-a273-5d249d357fa2" />

## sources:
https://docs.spring.io/spring-framework/docs/1.2.x/reference/beans.html





























