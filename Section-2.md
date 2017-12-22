Spring:

	- is predominantly used to develop web applications within Java
	- Supports dependency injections. If one Java object depends on another, the dependent object can be injected 
	  into the first using XML
	  
	  
Setting up Spring through Maven:
	
	- Add the following dependencies:
		1) spring-core
		2) spring-beans
		3) spring-context
		
ApplicationContext is a bean container and is a class that can instantiate beans
BeanFactory can also be used instead of ApplicationContext, however is lower-level

		ApplicationContext context = new FileSystemXmlApplicationContext("beans.xml");
		
		Person person = (Person)context.getBean("person");
		person.speak();
		
		/*
		1) FileSystemXmlApplicationContext reads the beans.xml file and instantiates any beans within.
		2) context.getBean("person") then fetches the Person bean, which can now be used as a normal object

		*/


// CODE SNIPPET:

		// ApplicationContext is a bean container and is a class that can instantiate beans
		// This line creates a bean container. The the file which contains all beans for this project
		// is located within the root directory, so /beans.xml
		ApplicationContext context = new FileSystemXmlApplicationContext("src/main/java/com/abdulqadirsprojects/springCourse/beans/beans.xml");
		
		// The bean attribute name in 'beans.xml' is called 'person'
		// context is caste using the correct class, 'Person'
		Person person = (Person)context.getBean("person");
		person.speak();
		
		System.out.println(person);
		
		((FileSystemXmlApplicationContext)context).close();
		
		/* Usual way of creating a class object and using it:
		 		
		Person person = new Person();
		person.speak();
		
		*/

		
Since beans are just representations of POJO classes, they can also have custom custructors. Within the xml file 
for beans (beans.xml in the context of current example), the constructor arguments can be set as follows:
	
	<bean id="person" class="com.abdulqadirsprojects.springCourse.Person">
		<constructor-arg value="777" name="id" type="int"></constructor-arg>
		<constructor-arg value="Mary" name="name" type="String"></constructor-arg>
	</bean>
	
	defining the type is optional.
	

Dependency Injection (DI):

	- If an object requires another object within it, the second object can be injected into the first  object
	
	<bean id="person"
		class="com.abdulqadirsprojects.springCourse.Person">
		<constructor-arg value="777" name="id" type="int"></constructor-arg>
		<constructor-arg value="Mary" name="name" type="String"></constructor-arg>
		<property name="taxId" value="123"></property>
		<property name="address" ref="address"></property>
	</bean>

	<bean id="address" class="com.abdulqadirsprojects.springCourse.Address">
		<constructor-arg name="street" type="String" value="cambridge crescent"></constructor-arg>
		<constructor-arg name="postcode" type="String" value="HP13"></constructor-arg>
	</bean>
	
	Above, Person depends on Address. Address is therefore set as a property within Person, using Address id,
	'address' as the ref.
	
	
Beans are, by default, a Singleton. Creating a new instance of a bean will, by default, return the same instance
each time. This can be changed by changing the bean scope:

	<bean id="person"
		class="com.abdulqadirsprojects.springCourse.Person"
		scope="prototype">
		<constructor-arg value="777" name="id" type="int"></constructor-arg>
		<constructor-arg value="Mary" name="name" type="String"></constructor-arg>
		<property name="taxId" value="123"></property>
		<property name="address" ref="address"></property>
	</bean>
	
	
	By default the scope would be 'singleton', but here has been changed to 'prototype'. New instances of the 
	object (new prototype) can therefore be created.
	
When a bean is created (initialised), the constructor is called to set all of its properties. However, a method 
called 'init' can also be run just after the bean's properties have been set: 

	<bean id="person"
		class="com.abdulqadirsprojects.springCourse.Person" scope="prototype"
		init-method="onCreate">
		<constructor-arg value="777" name="id" type="int"></constructor-arg>
		<constructor-arg value="Mary" name="name" type="String"></constructor-arg>
		<property name="taxId" value="123"></property>
		<property name="address" ref="address"></property>
	</bean>
	
	here the init method is set to 'onCreate' (a custom made method within Person class). This therefore be called
	after attributes have been set.
	
	
	A destroy method can also be set, which runs when closing the ApplicationContext
	
	<bean id="person"
		class="com.abdulqadirsprojects.springCourse.Person" scope="singleton"
		init-method="onCreate" destroy-method="onDestroy">
		<constructor-arg value="777" name="id" type="int"></constructor-arg>
		<constructor-arg value="Mary" name="name" type="String"></constructor-arg>
		<property name="taxId" value="123"></property>
		<property name="address" ref="address"></property>
	</bean>
	
	Destroy methods only run when the scope is 'singleton', and won't automatically run if set to prototype. This 
	is because Spring does not manage the entire lifecycle of a bean that is set to prototype.
	
Default init and destroy methods can be created for all beans within a Spring Bean Configuration file

A factory method can be used to initialise a method instead of using a Constructor (although factory method would 
still be using the class' constructor to initialise the object):

	...Person.java:
	
	// factory method 
	public static Person getInstance(int id, String name) {
		System.out.println("Creating Person using factory method.");
		return new Person(id, name);
	}
	
	
	..beans.xml:
	
	<bean id="person"
		class="com.abdulqadirsprojects.springCourse.Person" scope="singleton"
		init-method="onCreate" destroy-method="onDestroy"
		factory-method="getInstance">
		<constructor-arg value="777" name="id" type="int"></constructor-arg>
		<constructor-arg value="Mary" name="name" type="String"></constructor-arg>
		<property name="taxId" value="123"></property>
		<property name="address" ref="address"></property>
	</bean>


A factory method is just another way of creating a Bean. A factory class can also be created, whose factory method
wouldn't have to be static

****************

Factory Pattern:

	- consists of creating a factory class that has one or more factory methods
	- used when wanting to create lots of objects with the same inteface, or having the same parent
	- used when creating an object is complex (e.g. lots of constructor parameters)
	- used when it's possible to simplify choice of objects

	
	- basic idea is to have a class with a static method which creates an object based on what we want


****************

P Namespace can be used to set property tags of a bean in a different way. e.g:

	<bean id="address2" class="com.abdulqadirsprojects.springCourse.Address" p:street="23 Vinyard Lane" 
		p:postcode="6789">	
	</bean>
	
	(the xml page has to be defined with: 	xmlns:p="http://www.springframework.org/schema/p") 
	
	// this achieves the exact same result as this:
	
	<bean id="address2" class="com.abdulqadirsprojects.springCourse.Address">		
		<property name="street" value="123"></property>
		<property name="postcode" value="6789"></property>
	</bean>
	
	
How to set list or set parameter arguments, or properties, or constructor arguments in Sptring:

Beans can also contain Lists/Sets as parameter arguments or properties. e.g. for the following constructor:

	public FruitBasket(String name, List<String> fruits) {
		this.name = name;
		this.fruits = fruits;
	}
	
	The bean would be:

	<bean id="basket" class="com.abdulqadirsprojects.springCourse.FruitBasket">
		<constructor-arg value="John's basket"></constructor-arg>
		<constructor-arg>
			<list>
				<value>apple</value>
				<value>banana</value>
				<value>orange</value>
				<value>kiwi</value>
				<value>pear</value>
			</list>
		</constructor-arg>
	</bean>
	
	
	
	We can also represent sets (i.e. not have duplicate values):
	
		<bean id="basket" class="com.abdulqadirsprojects.springCourse.FruitBasket">
		<constructor-arg value="John's basket"></constructor-arg>
		<constructor-arg>
			<set>
				<value>apple</value>
				<value>banana</value>
				<value>orange</value>
				<value>kiwi</value>
				<value>pear</value>
				<value>orange</value>
			</set>
		</constructor-arg>
	</bean>
