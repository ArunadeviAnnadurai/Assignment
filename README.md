[EmployeeCounter.java](https://github.com/user-attachments/files/35506392/EmployeeCounter.java)
//EmployeeCounter
# Assignmentpackage com.java.basics;

public class EmployeeCounter {
	static int count=0;
	void register() {
		count++;
	}

	public static void main(String[] args) {
		EmployeeCounter e1=new EmployeeCounter();
		e1.register();
		
		EmployeeCounter e2=new EmployeeCounter();
		e2.register();
		
		EmployeeCounter e3=new EmployeeCounter();[EmployeeCounter.java](https://github.com/user-attachments/files/35506913/EmployeeCounter.java)

		e3.register();
		
		System.out.println("Total Employees:"+count);
	}
  }
[StudentRegisterarion.java](https://github.com/user-attachments/files/35507054/StudentRegisterarion.java)

  package com.java.basics;

public class StudentRegisterarion {
	String name;
	int rollNumber;
	
	void register(String StudentName,int rollNo) {
		name=StudentName;
		rollNumber=rollNo;
	}
	void display() {
		System.out.println("Name:"+name);
		System.out.println("Roll Number:"+rollNumber);
	}

	public static void main(String[] args) {
		StudentRegisterarion s1=new StudentRegisterarion();
		StudentRegisterarion s2=new StudentRegisterarion();
		StudentRegisterarion s3=new StudentRegisterarion();
		
		s1.register("Aruna",101);
		s2.register("Bharathi", 102);
		s3.register("Selva", 103);
		
		s1.display();
		s2.display();
		s3.display();
		
	}

}

[ElectricityBill.java](https://github.com/user-attachments/files/35507069/ElectricityBill.java)
package com.java.basics;
import java.util.Scanner;
public class ElectricityBill {
	void calculateBill(int units) {
		double bill=0;
		int remaining=units;
		
		if(remaining<100) {
			bill=bill+(remaining*2);
			remaining=0;
		}
		else {
			bill=bill+(remaining*2);
			remaining=remaining-100;
		}
		
		if(remaining>100) {
			bill=bill+(remaining*3);
			remaining=remaining-100;
		}
		else {
			bill=bill+(remaining*3);
			remaining=0;
		}
		
		if(remaining>0) {
			bill=bill+(remaining*5);
		}
		
		System.out.println("Electricity Bill:Rs."+bill);
	}

	public static void main(String[] args) {
		Scanner sc=new Scanner(System.in);
		System.out.print("Enter units:");
		int units=sc.nextInt();
		ElectricityBill obj=new ElectricityBill();
		obj.calculateBill(units);
		sc.close();

	}

}




