Il file di properties para l'applicazione è :
> web-template-spring-boot.properties

Stato escluso dal war, quando parte 'applicazione potrebbe dare errore perché bisogna aggiungere la cartella dove se trova il file properties sul classpath.
```xml
<resources>
    <resource>
        <directory>src/main/resources</directory>
        <filtering>true</filtering>
        <excludes>
          <exclude>**/web-template-spring-boot.properties</exclude>
          <exclude>static/**</exclude>
        </excludes>
    </resource>    
</resources>
```

![Aggiungere la cartella sul classpath del IDE](https://github.com/peruvianit/hexagonal-Architecture-spring-boot/blob/develop/web-template-spring-boot-wiki/images/config_classpath.png)

L'implementazione in java :
```java
package it.peruvanit.config;

import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.PropertySource;

import lombok.Data;

@Configuration
@PropertySource(value="classpath:web-template-spring-boot.properties", ignoreResourceNotFound=false)
@ConfigurationProperties(prefix = "io.peruvianit")
@Data
public class ApplicationConfig{
	
	private App app;
	
	@Data
	public static class App{
		private String code;
	}
	
}
```
Questa implementazione è per evitare usare 
> @Value("${io.peruvianit.app.code}")

invece viene implementato con @Autowired de la classe **ApplicationConfig**
```java
package io.peruvianit.web.controller.home;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;

import it.peruvanit.config.ApplicationConfig;

@Controller
@RequestMapping(HomeController.URL_BASE)
public class HomeController{
	
	@Autowired
	private ApplicationConfig conf;
	
	/**
	 * BaseRequest URL di input
	 */
	public static final String URL_BASE = "/private/";

	/**
	 * Viste di output
	 */
	public static final String VIEW_HOME = "/home/home";

	@GetMapping({ "", URL_BASE })
	public String home(Model model) {
		model.addAttribute("prop", conf.getApp().getCode());
		return VIEW_HOME;
	}	
}
```
