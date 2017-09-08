Welcome to the selenium_assignments wiki!

#assignment 1

package com.basics.com;

import java.util.concurrent.TimeUnit;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
//import org.openqa.selenium.ie.InternetExplorerDriver;

public class assignment1 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		WebDriver driver;
		System.setProperty("webdriver.chrome.driver","H:\\Selenium\\chromedriver.exe");
		driver=new ChromeDriver();
		//System.setProperty("webdriver.ie.driver","H:\\Selenium\\IEDriverServer.exe");
		//driver = new InternetExplorerDriver();
		
		driver.manage().timeouts().implicitlyWait(10, TimeUnit.SECONDS);
		
		String data = "Brokerage Products: Not FDIC Insured • No Bank Guarantee • May Lose Value";
	
		driver.get("https://www.schwab.com/");
		
		String element = driver.findElement(By.xpath("//*[@id='homeContainer']/footer/div/p[3]")).getText();
	//	String element = driver.findElement(By.xpath("//*[@id='globalDisclaimer']/div/div/div")).getAttribute("title");
				
		if(element.equalsIgnoreCase(data)) {
			System.out.println(element);
			System.out.println("Message found");
			driver.quit();
		}else{    
            	System.out.println("Message not found");
            	driver.quit();
        }
	}

}


