The research below comes from the following site: 

`https://howtoprogramwithjava.com/hibernate-manytoone-unidirectional-tutorial/`


Any relationship can be either undirectional or bi-directional. 

## @OneToMany Unidirectional 


Let us first look at a One-To-Many unidirectional mapping. In this mapping, the One class ( Parent class) gets the @OneToMany annotation whereas the child class gets the @ManyToOne annotation. THe author further states that in order to implement a unidirectional one to many relation the proper way, we only need to put the @ManyToOne annotation on the many side of the relation ( The Child class) . 

This is how it will look like (Assuming we have a relation between Employer and Employees): 

` @ManyToOne(cascade=CascadeType.ALL)  `
    `public Employer getEmployer()  `
    `{  `
        `return employer;  `
    `}  `

What is CascadeType.ALL? 

This simply means that if for instance we delete the employer object, then all associated employee bjects will be deleted as well. Also, let's say that we are adding data in the DB and we created employee object in our controller like following: 

       ` Employer employer = new Employer();  `
        `employer.setEmployerName("Employer 1");  `
          
        `Employee employee1 = new Employee();  `
        `employee1.setEmployeeName("Trevor Page");  `
        `employee1.setEmployer(employer);  `
         `employeeDao.save(employee1);  `  

Here, we are creating both emplyee and employer objects but we are only saving the employee object in the DB. With CascadeType.ALL, Hibernate will check to see whether the associated employer of this emplyee object is created or not. If it is not created, then it will create it automatically and then associate it with this emplouee. If the appropriate “employer” row already exists in the database, then it will just insert the child row and assign the appropriate foreign key to the child row.


## @OneToMany bidirectional 

When we have a bidirectional relationship between objects, it means that we are able to access Object A from Object B, and Object B from Object A.

When you traverse from the “Many” side to the “One” side, you only need to make reference to one object, which is why the Employee class holds a single reference to an Employer class via the private Employer employer instance variable.

It's mandatory to use the mappedBy property when creating a bidirectional relationship in Hibernate.

The mappedBy property is what we use to tell Hibernate which variable we are using to represent the parent class in our child class. If you were to look at the class definition for the child class (Employee) you will see that we have declared an instance variable called employer, which is what we used to establish our relationship. All we are doing here is we are telling the Employer class which variable the Employee class is using to create the relationship.

So, in our employer class, we have somethin like this: 

 @OneToMany(cascade=CascadeType.ALL, mappedBy="employer")  
    public Set<employee> getEmployees()  
    {  
        return employees;  
    }  

This tells hibernate that we are using employer variable to represent the parent class (Employer) in our child class Employee. And If you look at Employee class, you will indeed see that there is a variable called "employer". 

**Note: In a bi-directional relation, we haven't made any changes to the Employee class. We just added a @OneToMany annotation in the parent class and added the mapped by property together with the cascade property. **

What you need to know is that since we have a bidirectional relationship, this means we need to assign objects to EACH side of the relationship. This means that we need to populate both the employee.setEmployer() as well as the employer.setEmployees(). It’s absolutely critical that this be done correctly.

To persist all the objects correctly you’ll need to follow these generic steps:

Instantiate/Load parent object

Instantiate/Load child objects

Set the parent object in the child objects

Create a collection of child objects

Set the collection of child objects on the parent

Save the parent.

https://howtoprogramwithjava.com/hibernate-onetomany-bidirectional-relationship/