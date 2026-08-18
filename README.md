# Student_Depression_Dataset_Tableau

Step 1: Create Table
CREATE TABLE student_lifestyle_metrics (
    student_id INT PRIMARY KEY,
    sleep_duration VARCHAR(50),
    study_hours INT,
    study_satisfaction INT,
    academic_pressure INT,
    financial_stress INT
);

 Step 2: Insert Sample Data
INSERT INTO student_lifestyle_metrics 
(student_id, sleep_duration, study_hours, study_satisfaction, academic_pressure, financial_stress) 
VALUES
(1, '5-6 hours', 4, 3, 2, 5),
(2, '7-8 hours', 10, 5, 1, 2),
(3, 'Less than 5 hours', 2, 1, 3, 3),
(4, 'More than 8 hours', 8, 4, 2, 1);

Step 3: Data Cleaning & Standardized Categorization
UPDATE student_lifestyle_metrics
SET sleep_duration = TRIM(sleep_duration);

 Step 4: Sorted Aggregations for Tableau Connection
 Sleep Duration & Student Count (SD & SC)
SELECT 
    sleep_duration, 
    COUNT(student_id) AS student_count
FROM student_lifestyle_metrics
GROUP BY sleep_duration
ORDER BY 
    CASE sleep_duration
        WHEN 'Less than 5 hours' THEN 1
        WHEN '5-6 hours' THEN 2
        WHEN '7-8 hours' THEN 3
        WHEN 'More than 8 hours' THEN 4
    END;

-- Study Hours & Student Count (SH & SC)
SELECT 
    study_hours, 
    COUNT(student_id) AS student_count
FROM student_lifestyle_metrics
GROUP BY study_hours
ORDER BY study_hours ASC;

-- Study Satisfaction & Student Count (SS & SC)
SELECT 
    study_satisfaction, 
    COUNT (student_id) AS student_count
FROM student_lifestyle_metrics
GROUP BY study_satisfaction
ORDER BY study_satisfaction ASC;

-- Academic Pressure & Student Count (AP & SC)
SELECT 
    academic_pressure, 
    COUNT(student_id) AS student_count
FROM student_lifestyle_metrics
GROUP BY academic_pressure
ORDER BY student_count DESC;

-- Financial Stress & Student Count (FS & SC)
SELECT 
    financial_stress, 
    COUNT(student_id) AS student_count
FROM student_lifestyle_metrics
GROUP BY financial_stress
ORDER BY student_count DESC;
