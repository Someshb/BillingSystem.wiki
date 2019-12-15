Welcome to the BillingSystem. This is my another small contribution to developers community to get started with
DotNet Core 2.1 with multitier application.
Here I have added one  menu [CustomerList] in DotNetCore default Empty template.
By clicking on that link user can do some crud operation with CustomerModel.

DB Script --
--- Run the following Table and store procedure script in your database ---

----Table Script -----

CREATE TABLE [dbo].[Customers](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Name] [nvarchar](50) NULL,
	[Address1] [nvarchar](50) NULL,
	[Address2] [nvarchar](50) NULL,
	[Email] [nvarchar](50) NULL,
	[Country] [nvarchar](50) NULL,
	[State] [nvarchar](50) NULL,
	[City] [nvarchar](50) NULL,
	[Pin] [nvarchar](50) NULL,
	[Region] [nvarchar](50) NULL,
	[HiringDate] [datetime] NULL,
	[ContactNumber] [varchar](50) NULL,
 CONSTRAINT [PK_dbo.Customers] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO


---- Store Procedure ---


--1.
CREATE PROCEDURE [dbo].[CreateCustomer]
	-- Add the parameters for the stored procedure here
	             @Name Nvarchar(50),
                 @Address1 Nvarchar(50),
                 @Address2 Nvarchar(50),
                 @Email Nvarchar(50),
                 @State Nvarchar(50),
                 @City Nvarchar(50),
                 @Pin Nvarchar(50),
                 @Region Nvarchar(50),
				 @Country Nvarchar(50)
AS
BEGIN
	-- SET NOCOUNT ON added to prevent extra result sets from
	-- interfering with SELECT statements.
	SET NOCOUNT ON;

    -- Insert statements for procedure here
	INSERT INTO [dbo].[Customers]
           (
		    [Name]
           ,[Address1]
           ,[Address2]
           ,[Email]
           ,[Country]
           ,[State]
           ,[City]
           ,[Pin]
           ,[Region]
		   
            )
     VALUES
           (
		    @Name
           ,@Address1
           ,@Address2
           ,@Email
           ,@Country
           ,@State
           ,@City
           ,@Pin
           ,@Region
      )
END

--2.
CREATE PROCEDURE [dbo].[GetCustomerByName]
	-- Add the parameters for the stored procedure here
	             @Name Nvarchar(50)         
                 
AS
BEGIN
	-- SET NOCOUNT ON added to prevent extra result sets from
	SET NOCOUNT ON;
		
    SELECT * From [dbo].Customers WHERE [Name] LIKE '%' + @Name + '%';
END


--3.

CREATE PROCEDURE [dbo].[UpdateCustomer]
	-- Add the parameters for the stored procedure here
	             @Id INT
				,@Name nvarchar(50)
				,@Address1 nvarchar(50)
				,@Address2 nvarchar(50)
				,@Email nvarchar(50)
				,@Country nvarchar(50)
				,@State nvarchar(50)
				,@City nvarchar(50)
				,@Pin   nvarchar(50)
				,@Region nvarchar(50)
				,@HiringDate  datetime
                 
AS
BEGIN
	-- SET NOCOUNT ON added to prevent extra result sets from
	SET NOCOUNT ON;
		
    UPDATE [dbo].[Customers]
		   SET   [Name] =     @Name
				,[Address1] = @Address1
				,[Address2] = @Address2
				,[Email] =    @Email
				,[Country] =  @Country
				,[State] =    @State
				,[City] =     @City
				,[Pin] =      @Pin  
				,[Region] =   @Region
				,[HiringDate] = @HiringDate
			    WHERE Id = @Id
END


--------------------------------- *************************  -------------------------------
I have used the following technology in this project.
-------------------------------------------------------------


1. Dot Net core 2.1
2. For good performance I have used  Dapper lite weight ORM.
3. With Logger in your local drive [Change as per your requirements]
4. After download to run the project successfully, please change the connection string in appsettings.json file.
   Please check the following portion in asssettings.json -
   "ConnectionStrings": {
    "BillingdbConnection": "Data Source=<%YourDBServer%>;Initial Catalog=BillingSystem;Integrated Security=True;Connection  Timeout=60;"
  }
5. Development IDE, Visual Studio 2019 community version

--------------------------------------------------------------------------
Architecture :
Multilayer architecture [N layered]





