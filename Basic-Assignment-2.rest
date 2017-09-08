package com.basics.com;

import java.util.List;
import java.util.concurrent.TimeUnit;


import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.Select;

public class Assignment2 {
	public static void main(String[] args) {
		// TODO Auto-generated method stub
	//	String data = "selenium";
		WebDriver driver;
		System.setProperty("webdriver.chrome.driver","H:\\Selenium\\chromedriver.exe");
		driver=new ChromeDriver();
		driver.manage().window().maximize();
		driver.manage().timeouts().implicitlyWait(10, TimeUnit.SECONDS);
		driver.get("https://schweb.schwab.com/");
		driver.findElement(By.xpath("//input[@id='txtGlobalSearch']")).sendKeys("TWR");
		driver.findElement(By.xpath("//*[@id='btnGlobalSearch']")).click();
		driver.findElement(By.xpath("//*[@id='ctl00_ctl36_g_6ebd6661_2511_4dc6_9a32_9ead1f180573_csr3_item_itemTitleLink']")).click();	
		//driver.findElement(By.xpath("//*[@id='ctl00_ctl36_g_6ebd6661_2511_4dc6_9a32_9ead1f180573_csr2_item_itemTitleLink']")).click();
		driver.findElement(By.xpath("//button[contains(text(),'Click to select tool and submit TWR')]")).click();
		driver.findElement(By.xpath("//*[@id='tools']")).click();
		Select oSelect = new Select(driver.findElement(By.xpath("//*[@id='tools']")));
		List <WebElement> elementCount = oSelect.getOptions();
	//	int iSize = elementCount.size();
		String sValue = elementCount.get(22).getText();
		System.out.println(sValue);	
		
	
	 
//		for(int i =0; i<iSize ; i++){
//			String sValue = elementCount.get(22).getText();
//			System.out.println(sValue);		
//			}
		