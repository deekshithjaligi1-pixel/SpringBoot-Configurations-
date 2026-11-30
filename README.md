# SpringBoot Basics-
SOLVED QUESTIONS DAILY Consistency 
------------------------------------ Optional Depencency  ---------------------------------------
package SpringBootPractice.controller;

import java.util.Optional;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import componentScam.GreetingService;


@RestController
public class OptionalDependencyController {
	
	private GreetingService greetingservice;
	private Optional<GreetingService> optionalGreetingService;
	
	
	@GetMapping("optional/dependency/greeting")
	public  String getGreeting() {
		if (greetingservice==null) {
			return "default Greeting";
		}
		return greetingservice.getGreeting();
	}
	
	@GetMapping("optional/greeting")
	public String getOptionalGreeting() {
		if (optionalGreetingService==null) {
			return "Java's Optional Greeting Service!";
		}
		return optionalGreetingService.map(GreetingService::getGreeting)
				.orElse("default greeting1");
	}
	
	@Autowired(required=false)
	public void setGreetingService(GreetingService greetingservice) {
		this.greetingservice = greetingservice;
	}
	
	@Autowired
	public void setOptionalGreetingService(Optional<GreetingService> optionalGreetingService) {
		this.optionalGreetingService = optionalGreetingService;
	}
}


/*
 * Optional Dependency Injection  ( Benefits and Considerations )
 * Using Optional Dependencies is not only about handling absence beans
 * but also about designing your application for flexibility and resilience . 
 * However , remembering to handle the cases where these depedencies are missing 
 * to avoid null pointer exceptions or Other runtime issues.
