@SpringBootApplication
public class SpringBootSimpleApplication {

	public static void main(String[] args) {
		SpringApplication.run(SpringBootSimpleApplication.class, args);
	}
}

* @SpringBootApplication is actually the combination of @ComponentScan, @Configuration and @EnableAutoConfiguration
* SpringApplication - This class provides the bootstrap for the Spring Boot application that is executed in the main method. You need to pass the class that will be executed.

You can customize your spring boot application.

# SpringApplication Class
You can have a more advanced configuration using the Spring application, because you can create an instance out of it and do a lot more.

For Example everytime you run the application you can see a banner being displayed at the beginning of the application. The banner can be customized in different ways.

@SpringBootApplication
public class SpringBootSimpleApplication {

	public static void main(String[] args) {
		//SpringApplication.run(SpringBootSimpleApplication.class, args);
		SpringApplication app = new SpringApplication(SpringBootSimpleApplication.class);
		//add more features here
		app.setBanner(new Banner() {
			@Override
			public void printBanner(Environment environment, Class<?> sourceClass, PrintStream out) {
				out.print("\n\n\tThis is my own banner!\n\n".toUpperCase());				
			}
		});
	}
}

# SpringApplicationBuilder
The SpringApplicationBuilder class provides a fluent API and is a builder for SpringApplication and ApplicationContext instances. Everything that I showed you so far (with the SpringApplication) can be set with this builder. This is another way to configure your Spring Boot application. 

@SpringBootApplication
public class SpringBootSimpleApplication {

	public static void main(String[] args) {
		new SpringApplicationBuilder()
		.bannerMode(Banner.Mode.OFF)
		.sources(SpringApplication.class)
		.run(args);
	}
}

