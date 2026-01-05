# sql09
1. Procedure with IN parameter (Student Name) and OUT parameter (Student Mark)
Sample Table
CREATE TABLE Students (
    Student_Name VARCHAR(50),
    Marks INT
);

INSERT INTO Students VALUES
('Arun', 85),
('Bala', 78),
('Charan', 92);

Stored Procedure
DELIMITER $$

CREATE PROCEDURE Get_Student_Mark (
    IN p_student_name VARCHAR(50),
    OUT p_marks INT
)
BEGIN
    SELECT Marks
    INTO p_marks
    FROM Students
    WHERE Student_Name = p_student_name;
END$$

DELIMITER ;

Call the Procedure
CALL Get_Student_Mark('Arun', @result);
SELECT @result AS Student_Mark;

2. Procedure with INOUT Parameter (Employee ID → Salary)
Sample Table
CREATE TABLE Employees (
    Employee_ID INT,
    Salary INT
);

INSERT INTO Employees VALUES
(101, 45000),
(102, 38000),
(103, 52000);

Stored Procedure (INOUT Parameter)
DELIMITER $$

CREATE PROCEDURE Get_Employee_Salary (
    INOUT p_empid INT
)
BEGIN
    SELECT Salary
    INTO p_empid
    FROM Employees
    WHERE Employee_ID = p_empid;
END$$

DELIMITER ;

Call the Procedure
SET @emp = 101;
CALL Get_Employee_Salary(@emp);
SELECT @emp AS Employee_Salary;
