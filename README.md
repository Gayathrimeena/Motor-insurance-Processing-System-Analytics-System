# Motor-insurance-Processing-System-Analytics-System

## Introduction
This project is a Motor Insurance Management System developed using SQL. It manages all the core operations of an insurance company such as handling customers, vehicles, policies, quotes, premiums, and claims. The database is designed with multiple related tables to store and organize data efficiently, allowing easy retrieval and analysis. It also includes advanced SQL concepts like joins, triggers, views, stored procedures, and window functions to simulate real-world insurance operations.

## Objectives

1. To design a structured database for managing motor insurance data.
2. To store and maintain customer, vehicle, and policy information efficiently.
3. To automate insurance processes like premium calculation and claim handling.
4. To perform data analysis using SQL queries (e.g., reports, rankings, averages).
5. To implement advanced SQL features like triggers, views, and stored procedures.
6. To improve data consistency, accuracy, and performance using indexing and constraints.

## Database Creation
- Database: motor
- Tables: creating tables, users, customers, vehicles, policies, quotes, risk_factors, premium_calculations, claims, regions, reports.

## Table Creation and value insertion
``` sql
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role ENUM('ADMIN','AGENT','CUSTOMER') NOT NULL,
    email VARCHAR(100),
    phone VARCHAR(15),
    status ENUM('ACTIVE','BLOCKED') DEFAULT 'ACTIVE',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    dob DATE,
    gender VARCHAR(10),
    address TEXT,
    city VARCHAR(50),
    state VARCHAR(50),
    pincode VARCHAR(10),
    phone VARCHAR(15),
    email VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE vehicles (
    vehicle_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT,
    vehicle_number VARCHAR(20) UNIQUE,
    vehicle_type VARCHAR(50),
    manufacturer VARCHAR(50),
    model VARCHAR(50),
    manufacture_year INT,
    engine_number VARCHAR(50),
    chassis_number VARCHAR(50),
    fuel_type VARCHAR(20),
    registration_date DATE,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE policies (
    policy_id INT PRIMARY KEY AUTO_INCREMENT,
    policy_number VARCHAR(50) UNIQUE,
    customer_id INT,
    vehicle_id INT,
    policy_type VARCHAR(50),
    start_date DATE,
    end_date DATE,
    premium_amount DECIMAL(10,2),
    status ENUM('ACTIVE','EXPIRED','CANCELLED'),
    issued_by INT,
    issued_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (vehicle_id) REFERENCES vehicles(vehicle_id),
    FOREIGN KEY (issued_by) REFERENCES users(user_id)
);

CREATE TABLE quotes (
    quote_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT,
    vehicle_id INT,
    quote_number VARCHAR(50),
    premium_amount DECIMAL(10,2),
    valid_until DATE,
    created_by INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (vehicle_id) REFERENCES vehicles(vehicle_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id)
);

CREATE TABLE risk_factors (
    risk_id INT PRIMARY KEY AUTO_INCREMENT,
    vehicle_age INT,
    driver_age INT,
    location_risk_level VARCHAR(20),
    accident_history BOOLEAN,
    risk_score INT
);

CREATE TABLE premium_calculations (
    premium_id INT PRIMARY KEY AUTO_INCREMENT,
    quote_id INT,
    base_premium DECIMAL(10,2),
    risk_loading DECIMAL(10,2),
    tax DECIMAL(10,2),
    total_premium DECIMAL(10,2),
    calculation_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (quote_id) REFERENCES quotes(quote_id)
);

CREATE TABLE claims (
    claim_id INT PRIMARY KEY AUTO_INCREMENT,
    policy_id INT,
    claim_number VARCHAR(50) UNIQUE,
    claim_date DATE,
    claim_amount DECIMAL(10,2),
    claim_status ENUM('SUBMITTED','UNDER_REVIEW','APPROVED','REJECTED','PAID'),
	description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (policy_id) REFERENCES policies(policy_id)
);

CREATE TABLE regions (
    region_id INT PRIMARY KEY AUTO_INCREMENT,
    region_name VARCHAR(100),
    region_code VARCHAR(20)
);

CREATE TABLE reports (
    report_id INT PRIMARY KEY AUTO_INCREMENT,
    report_type VARCHAR(100),
    generated_by INT,
    generated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (generated_by) REFERENCES users(user_id)
);

alter table vehicles
add column color varchar(50);

INSERT INTO users (username, password_hash, role, email, phone, status) VALUES
('admin001', '$2y$10$hashedpass1', 'ADMIN', 'admin@insure.com', '9876543210', 'ACTIVE'),
('agent_chennai1', '$2y$10$hashedpass2', 'AGENT', 'agent1@insure.com', '9876543211', 'ACTIVE'),
('customer001', '$2y$10$hashedpass3', 'CUSTOMER', 'john.doe@email.com', '9876543212', 'ACTIVE'),
('agent_mumbai1', '$2y$10$hashedpass4', 'AGENT', 'mumbai1@insure.com', '9876543213', 'ACTIVE'),
('admin002', '$2y$10$hashedpass5', 'ADMIN', 'admin2@insure.com', '9876543214', 'ACTIVE'),
('agent_delhi1', '$2y$10$hashedpass6', 'AGENT', 'delhi1@insure.com', '9876543215', 'ACTIVE'),
('customer002', '$2y$10$hashedpass7', 'CUSTOMER', 'jane.smith@email.com', '9876543216', 'ACTIVE'),
('agent_bangalore1', '$2y$10$hashedpass8', 'AGENT', 'blr1@insure.com', '9876543217', 'ACTIVE'),
('customer003', '$2y$10$hashedpass9', 'CUSTOMER', 'rahul.kumar@email.com', '9876543218', 'ACTIVE'),
('agent_pune1', '$2y$10$hashedpass10', 'AGENT', 'pune1@insure.com', '9876543219', 'ACTIVE'),
('customer004', '$2y$10$hashedpass11', 'CUSTOMER', 'priya.sharma@email.com', '9876543220', 'ACTIVE'),
('agent_hyderabad1', '$2y$10$hashedpass12', 'AGENT', 'hyd1@insure.com', '9876543221', 'ACTIVE'),
('customer005', '$2y$10$hashedpass13', 'CUSTOMER', 'arjun.patel@email.com', '9876543222', 'ACTIVE'),
('agent_kolkata1', '$2y$10$hashedpass14', 'AGENT', 'kol1@insure.com', '9876543223', 'ACTIVE'),
('admin003', '$2y$10$hashedpass15', 'ADMIN', 'admin3@insure.com', '9876543224', 'ACTIVE'),
('customer006', '$2y$10$hashedpass16', 'CUSTOMER', 'meera.singh@email.com', '9876543225', 'ACTIVE'),
('agent_chennai2', '$2y$10$hashedpass17', 'AGENT', 'agent2@insure.com', '9876543226', 'ACTIVE'),
('customer007', '$2y$10$hashedpass18', 'CUSTOMER', 'vikas.roy@email.com', '9876543227', 'ACTIVE'),
('agent_mumbai2', '$2y$10$hashedpass19', 'AGENT', 'mumbai2@insure.com', '9876543228', 'BLOCKED'),
('customer008', '$2y$10$hashedpass20', 'CUSTOMER', 'anita.gupta@email.com', '9876543229', 'ACTIVE'),
('agent_delhi2', '$2y$10$hashedpass21', 'AGENT', 'delhi2@insure.com', '9876543230', 'ACTIVE'),
('customer009', '$2y$10$hashedpass22', 'CUSTOMER', 'suresh.nair@email.com', '9876543231', 'ACTIVE'),
('agent_bangalore2', '$2y$10$hashedpass23', 'AGENT', 'blr2@insure.com', '9876543232', 'ACTIVE'),
('customer010', '$2y$10$hashedpass24', 'CUSTOMER', 'deepa.rani@email.com', '9876543233', 'ACTIVE'),
('admin004', '$2y$10$hashedpass25', 'ADMIN', 'admin4@insure.com', '9876543234', 'ACTIVE'),
('agent_pune2', '$2y$10$hashedpass26', 'AGENT', 'pune2@insure.com', '9876543235', 'ACTIVE'),
('customer011', '$2y$10$hashedpass27', 'CUSTOMER', 'kiran.menon@email.com', '9876543236', 'ACTIVE'),
('agent_hyderabad2', '$2y$10$hashedpass28', 'AGENT', 'hyd2@insure.com', '9876543237', 'ACTIVE'),
('customer012', '$2y$10$hashedpass29', 'CUSTOMER', 'lata.bose@email.com', '9876543238', 'ACTIVE'),
('agent_kolkata2', '$2y$10$hashedpass30', 'AGENT', 'kol2@insure.com', '9876543239', 'ACTIVE');


INSERT INTO customers (first_name, last_name, dob, gender, address, city, state, pincode, phone, email) VALUES
('John', 'Doe', '1985-03-15', 'Male', '123 MG Road', 'Chennai', 'Tamil Nadu', '600001', '9876543212', 'john.doe@email.com'),
('Jane', 'Smith', '1990-07-22', 'Female', '45 Anna Salai', 'Chennai', 'Tamil Nadu', '600002', '9876543216', 'jane.smith@email.com'),
('Rahul', 'Kumar', '1988-11-10', 'Male', '78 T Nagar', 'Chennai', 'Tamil Nadu', '600017', '9876543218', 'rahul.kumar@email.com'),
('Priya', 'Sharma', '1992-04-05', 'Female', '12 Velachery Road', 'Chennai', 'Tamil Nadu', '600042', '9876543220', 'priya.sharma@email.com'),
('Arjun', 'Patel', '1987-09-18', 'Male', '56 Mount Road', 'Chennai', 'Tamil Nadu', '600028', '9876543222', 'arjun.patel@email.com'),
('Meera', 'Singh', '1991-01-30', 'Female', '89 Egmore', 'Chennai', 'Tamil Nadu', '600008', '9876543225', 'meera.singh@email.com'),
('Vikas', 'Roy', '1986-12-12', 'Male', '34 Triplicane', 'Chennai', 'Tamil Nadu', '600005', '9876543227', 'vikas.roy@email.com'),
('Anita', 'Gupta', '1989-06-25', 'Female', '67 Mylapore', 'Chennai', 'Tamil Nadu', '600004', '9876543229', 'anita.gupta@email.com'),
('Suresh', 'Nair', '1993-02-14', 'Male', '23 Adyar', 'Chennai', 'Tamil Nadu', '600020', '9876543231', 'suresh.nair@email.com'),
('Deepa', 'Rani', '1984-08-07', 'Female', '91 Besant Nagar', 'Chennai', 'Tamil Nadu', '600090', '9876543233', 'deepa.rani@email.com'),
('Kiran', 'Menon', '1990-05-19', 'Male', '45 Nungambakkam', 'Chennai', 'Tamil Nadu', '600034', '9876543236', 'kiran.menon@email.com'),
('Lata', 'Bose', '1987-10-03', 'Female', '78 Kodambakkam', 'Chennai', 'Tamil Nadu', '600024', '9876543238', 'lata.bose@email.com'),
('Ravi', 'Chandran', '1982-01-28', 'Male', '15 Tambaram', 'Chennai', 'Tamil Nadu', '600045', '9876543240', 'ravi.chandran@email.com'),
('Sneha', 'Pillai', '1994-03-11', 'Female', '29 Perungudi', 'Chennai', 'Tamil Nadu', '600096', '9876543241', 'sneha.pillai@email.com'),
('Mohan', 'Das', '1986-07-04', 'Male', '67 Pallavaram', 'Chennai', 'Tamil Nadu', '600043', '9876543242', 'mohan.das@email.com'),
('Geeta', 'Verma', '1991-09-16', 'Female', '34 Chrompet', 'Chennai', 'Tamil Nadu', '600044', '9876543243', 'geeta.verma@email.com'),
('Ajay', 'Reddy', '1988-12-22', 'Male', '88 Sholinganallur', 'Chennai', 'Tamil Nadu', '600119', '9876543244', 'ajay.reddy@email.com'),
('Pooja', 'Iyer', '1989-04-09', 'Female', '22 OMR', 'Chennai', 'Tamil Nadu', '600097', '9876543245', 'pooja.iyer@email.com'),
('Vijay', 'Lal', '1985-11-27', 'Male', '55 Thoraipakkam', 'Chennai', 'Tamil Nadu', '600115', '9876543246', 'vijay.lal@email.com'),
('Ritu', 'Malhotra', '1992-06-13', 'Female', '11 Medavakkam', 'Chennai', 'Tamil Nadu', '600100', '9876543247', 'ritu.malhotra@email.com'),
('Sanjay', 'Bhat', '1983-02-08', 'Male', '44 Pallikaranai', 'Chennai', 'Tamil Nadu', '600076', '9876543248', 'sanjay.bhat@email.com'),
('Nisha', 'Jain', '1990-10-20', 'Female', '77 Navalur', 'Chennai', 'Tamil Nadu', '600103', '9876543249', 'nisha.jain@email.com'),
('Karthik', 'Rao', '1987-05-15', 'Male', '33 Semmancheri', 'Chennai', 'Tamil Nadu', '600119', '9876543250', 'karthik.rao@email.com'),
('Divya', 'Krishnan', '1993-08-02', 'Female', '66 Siruseri', 'Chennai', 'Tamil Nadu', '603103', '9876543251', 'divya.krishnan@email.com'),
('Prakash', 'Seth', '1984-12-30', 'Male', '99 Kelambakkam', 'Chennai', 'Tamil Nadu', '603104', '9876543252', 'prakash.seth@email.com'),
('Swati', 'Agarwal', '1989-03-07', 'Female', '22 Muttukadu', 'Chennai', 'Tamil Nadu', '603112', '9876543253', 'swati.agarwal@email.com'),
('Naveen', 'Kumar', '1991-07-24', 'Male', '55 Kovalam', 'Chennai', 'Tamil Nadu', '603107', '9876543254', 'naveen.kumar@email.com'),
('Radha', 'Devi', '1986-11-11', 'Female', '88 Injambakkam', 'Chennai', 'Tamil Nadu', '600041', '9876543255', 'radha.devi@email.com'),
('Bala', 'Murugan', '1988-04-28', 'Male', '11 Neelankarai', 'Chennai', 'Tamil Nadu', '600115', '9876543256', 'bala.murugan@email.com'),
(' Lakshmi', 'Narasimhan', '1990-09-05', 'Female', '44 Uthandi', 'Chennai', 'Tamil Nadu', '600119', '9876543257', 'lakshmi.narasimhan@email.com');


INSERT INTO vehicles (customer_id, vehicle_number, vehicle_type, manufacturer, model, manufacture_year, engine_number, chassis_number, fuel_type, color, registration_date) VALUES
(1, 'TN01AB1234', 'Two Wheeler', 'Honda', 'Activa 6G', 2022, 'ENG001', 'CHS001', 'Petrol', 'Matte Black', '2022-03-15'),
(1, 'TN01AB5678', 'Four Wheeler', 'Maruti', 'Swift', 2020, 'ENG002', 'CHS002', 'Petrol', 'Pearl White', '2020-06-10'),
(2, 'TN02CD9012', 'Two Wheeler', 'TVS', 'Apache RTR 160', 2021, 'ENG003', 'CHS003', 'Petrol', 'Glossy Red', '2021-04-22'),
(2, 'TN02CD3456', 'Four Wheeler', 'Hyundai', 'Creta', 2023, 'ENG004', 'CHS004', 'Petrol', 'Titanium Grey', '2023-01-18'),
(3, 'TN03EF7890', 'Two Wheeler', 'Bajaj', 'Pulsar NS200', 2022, 'ENG005', 'CHS005', 'Petrol', 'Neon Blue', '2022-07-05'),
(4, 'TN04GH2345', 'Four Wheeler', 'Tata', 'Nexon', 2021, 'ENG006', 'CHS006', 'Diesel', 'Royal Blue', '2021-09-12'),
(5, 'TN05IJ6789', 'Two Wheeler', 'Hero', 'Splendor', 2020, 'ENG007', 'CHS007', 'Petrol', 'Candy Red', '2020-11-30'),
(6, 'TN06KL1234', 'Four Wheeler', 'Mahindra', 'XUV300', 2022, 'ENG008', 'CHS008', 'Petrol', 'Everest White', '2022-02-14'),
(7, 'TN07MN5678', 'Two Wheeler', 'Royal Enfield', 'Classic 350', 2023, 'ENG009', 'CHS009', 'Petrol', 'Jodhpur Green', '2023-03-20'),
(8, 'TN08OP9012', 'Four Wheeler', 'Kia', 'Seltos', 2022, 'ENG010', 'CHS010', 'Diesel', 'Aurora Black', '2022-05-08'),
(9, 'TN09QR3456', 'Two Wheeler', 'Yamaha', 'FZ-S FI', 2021, 'ENG011', 'CHS011', 'Petrol', 'Metallic Grey', '2021-08-15'),
(10, 'TN10ST7890', 'Four Wheeler', 'Honda', 'City', 2023, 'ENG012', 'CHS012', 'Petrol', 'Platinum White', '2023-07-22'),
(11, 'TN11UV1234', 'Two Wheeler', 'Suzuki', 'Access 125', 2022, 'ENG013', 'CHS013', 'Petrol', 'Pearl Blue', '2022-10-10'),
(12, 'TN12WX5678', 'Four Wheeler', 'Volkswagen', 'Virtus', 2023, 'ENG014', 'CHS014', 'Petrol', 'Candy White', '2023-01-05'),
(13, 'TN13YZ9012', 'Two Wheeler', 'KTM', 'Duke 200', 2022, 'ENG015', 'CHS015', 'Petrol', 'Electronic Orange', '2022-04-18'),
(14, 'TN14AB3456', 'Four Wheeler', 'Toyota', 'Innova Crysta', 2021, 'ENG016', 'CHS016', 'Diesel', 'Super White', '2021-12-03'),
(15, 'TN15CD7890', 'Two Wheeler', 'Honda', 'Shine', 2020, 'ENG017', 'CHS017', 'Petrol', 'Midnight Black', '2020-03-12'),
(16, 'TN16EF1234', 'Four Wheeler', 'Ford', 'EcoSport', 2019, 'ENG018', 'CHS018', 'Petrol', 'Lightning Blue', '2019-09-25'),
(17, 'TN17GH5678', 'Two Wheeler', 'Bajaj', 'Dominar 400', 2023, 'ENG019', 'CHS019', 'Petrol', 'Charcoal Black', '2023-06-14'),
(18, 'TN18IJ9012', 'Four Wheeler', 'MG', 'Hector', 2022, 'ENG020', 'CHS020', 'Petrol', 'Candy White', '2022-11-28'),
(19, 'TN19KL3456', 'Two Wheeler', 'Hero', 'Xtreme 160R', 2023, 'ENG021', 'CHS021', 'Petrol', 'Stallion Black', '2023-02-09'),
(20, 'TN20MN7890', 'Four Wheeler', 'Skoda', 'Slavia', 2023, 'ENG022', 'CHS022', 'Petrol', 'Carbon Steel', '2023-04-17'),
(21, 'TN21OP1234', 'Two Wheeler', 'TVS', 'Ronin', 2022, 'ENG023', 'CHS023', 'Petrol', 'Deluxe Red', '2022-08-30'),
(22, 'TN22QR5678', 'Four Wheeler', 'Jeep', 'Compass', 2021, 'ENG024', 'CHS024', 'Diesel', 'Firecracker Red', '2021-07-06'),
(23, 'TN23ST9012', 'Two Wheeler', 'Yamaha', 'MT 15', 2023, 'ENG025', 'CHS025', 'Petrol', 'Racing Blue', '2023-05-20'),
(24, 'TN24UV3456', 'Four Wheeler', 'Citroen', 'C3', 2022, 'ENG026', 'CHS026', 'Petrol', 'Polar White', '2022-12-15'),
(25, 'TN25WX7890', 'Two Wheeler', 'Royal Enfield', 'Meteor 350', 2021, 'ENG027', 'CHS027', 'Petrol', 'Stellar Blue', '2021-10-22'),
(26, 'TN26YZ1234', 'Four Wheeler', 'Renault', 'Kiger', 2022, 'ENG028', 'CHS028', 'Petrol', 'Moonlight Silver', '2022-03-08'),
(27, 'TN27AB5678', 'Two Wheeler', 'Honda', 'Unicorn 150', 2020, 'ENG029', 'CHS029', 'Petrol', 'Pearl Igneous Black', '2020-05-14'),
(28, 'TN28CD9012', 'Four Wheeler', 'Nissan', 'Magnite', 2023, 'ENG030', 'CHS030', 'Petrol', 'Blade Silver', '2023-09-11');


INSERT INTO policies (policy_number, customer_id, vehicle_id, policy_type, start_date, end_date, premium_amount, status, issued_by) VALUES
('POL001/2026', 1, 1, 'Comprehensive', '2026-03-15', '2027-03-14', 8500.00, 'ACTIVE', 2),
('POL002/2026', 1, 2, 'Comprehensive', '2026-01-10', '2027-01-09', 24500.00, 'ACTIVE', 4),
('POL003/2026', 2, 3, 'Third Party', '2026-04-22', '2027-04-21', 4200.00, 'ACTIVE', 7),
('POL004/2026', 2, 4, 'Comprehensive', '2026-02-18', '2027-02-17', 32800.00, 'ACTIVE', 23),
('POL005/2026', 3, 5, 'Comprehensive', '2026-07-05', '2027-07-04', 6800.00, 'ACTIVE', 6),
('POL006/2026', 4, 6, 'Comprehensive', '2026-10-12', '2027-10-11', 27500.00, 'ACTIVE', 21),
('POL007/2026', 5, 7, 'Third Party', '2026-12-30', '2027-12-29', 3100.00, 'ACTIVE', 11),
('POL008/2026', 6, 8, 'Comprehensive', '2026-03-14', '2027-03-13', 31200.00, 'ACTIVE', 17),
('POL009/2026', 7, 9, 'Comprehensive', '2026-04-20', '2027-04-19', 12500.00, 'ACTIVE', 29),
('POL010/2026', 8, 10, 'Comprehensive', '2026-06-08', '2027-06-07', 28900.00, 'ACTIVE', 26),
('POL011/2026', 9, 11, 'Third Party', '2026-09-15', '2027-09-14', 3800.00, 'ACTIVE', 13),
('POL012/2026', 10, 12, 'Comprehensive', '2026-08-22', '2027-08-21', 26500.00, 'ACTIVE', 24),
('POL013/2026', 11, 13, 'Comprehensive', '2026-05-18', '2027-05-17', 9800.00, 'ACTIVE', 8),
('POL014/2026', 12, 14, 'Comprehensive', '2026-02-05', '2027-02-04', 45600.00, 'ACTIVE', 16),
('POL015/2026', 13, 15, 'Third Party', '2026-04-12', '2027-04-11', 2900.00, 'ACTIVE', 3),
('POL016/2026', 14, 16, 'Comprehensive', '2026-10-25', '2027-10-24', 21800.00, 'EXPIRED', 22),
('POL017/2026', 15, 17, 'Comprehensive', '2026-07-14', '2027-07-13', 14200.00, 'ACTIVE', 27),
('POL018/2026', 16, 18, 'Comprehensive', '2026-12-28', '2027-12-27', 34700.00, 'ACTIVE', 12),
('POL019/2026', 17, 19, 'Third Party', '2026-03-09', '2027-03-08', 4500.00, 'ACTIVE', 30),
('POL020/2026', 18, 20, 'Comprehensive', '2026-05-17', '2027-05-16', 29800.00, 'ACTIVE', 19),
('POL021/2026', 19, 21, 'Comprehensive', '2026-09-30', '2027-09-29', 7200.00, 'ACTIVE', 14),
('POL022/2026', 20, 22, 'Comprehensive', '2026-08-06', '2027-08-05', 38500.00, 'ACTIVE', 25),
('POL023/2026', 21, 23, 'Comprehensive', '2026-06-20', '2027-06-19', 11500.00, 'ACTIVE', 28),
('POL024/2026', 22, 24, 'Third Party', '2026-01-15', '2027-01-14', 5200.00, 'ACTIVE', 10),
('POL025/2026', 23, 25, 'Comprehensive', '2026-11-22', '2027-11-21', 13400.00, 'ACTIVE', 5),
('POL026/2026', 24, 26, 'Comprehensive', '2026-04-08', '2027-04-07', 18700.00, 'ACTIVE', 20),
('POL027/2026', 25, 27, 'Third Party', '2026-06-14', '2027-06-13', 3400.00, 'ACTIVE', 9),
('POL028/2026', 26, 28, 'Comprehensive', '2026-10-11', '2027-10-10', 16500.00, 'ACTIVE', 18),
('POL029/2026', 27, 29, 'Comprehensive', '2026-06-14', '2027-06-13', 8900.00, 'CANCELLED', 1),
('POL030/2026', 28, 30, 'Comprehensive', '2026-10-11', '2027-10-10', 19200.00, 'ACTIVE', 15);


INSERT INTO quotes (customer_id, vehicle_id, quote_number, premium_amount, valid_until, created_by) VALUES
(1, 1, 'QT001/2026', 8200.00, '2026-03-20', 2),
(1, 2, 'QT002/2026', 23800.00, '2026-01-15', 4),
(2, 3, 'QT003/2026', 4100.00, '2026-04-27', 7),
(2, 4, 'QT004/2026', 31500.00, '2026-01-23', 23),
(3, 5, 'QT005/2026', 6500.00, '2026-07-10', 6),
(4, 6, 'QT006/2026', 26500.00, '2026-10-17', 21),
(5, 7, 'QT007/2026', 3000.00, '2026-01-04', 11),
(6, 8, 'QT008/2026', 29800.00, '2026-03-19', 17),
(7, 9, 'QT009/2026', 12000.00, '2026-04-25', 29),
(8, 10, 'QT010/2026', 27500.00, '2026-06-13', 26),
(9, 11, 'QT011/2026', 3700.00, '2026-09-20', 13),
(10, 12, 'QT012/2026', 25500.00, '2026-08-27', 24),
(11, 13, 'QT013/2026', 9500.00, '2026-05-23', 8),
(12, 14, 'QT014/2026', 44000.00, '2026-02-10', 16),
(13, 15, 'QT015/2026', 2800.00, '2026-04-17', 3),
(14, 16, 'QT016/2026', 21000.00, '2026-10-30', 22),
(15, 17, 'QT017/2026', 13700.00, '2026-07-19', 27),
(16, 18, 'QT018/2026', 33200.00, '2026-01-02', 12),
(17, 19, 'QT019/2026', 4400.00, '2026-03-14', 30),
(18, 20, 'QT020/2026', 28500.00, '2026-05-22', 19),
(19, 21, 'QT021/2026', 7000.00, '2026-10-05', 14),
(20, 22, 'QT022/2026', 37200.00, '2026-08-11', 25),
(21, 23, 'QT023/2026', 11000.00, '2026-06-25', 28),
(22, 24, 'QT024/2026', 5000.00, '2026-01-20', 10),
(23, 25, 'QT025/2026', 12900.00, '2026-11-27', 5),
(24, 26, 'QT026/2026', 18000.00, '2026-04-13', 20),
(25, 27, 'QT027/2026', 3300.00, '2026-06-19', 9),
(26, 28, 'QT028/2026', 15800.00, '2026-10-16', 18),
(27, 29, 'QT029/2026', 8600.00, '2026-06-19', 1),
(28, 30, 'QT030/2026', 18500.00, '2026-10-16', 15);


INSERT INTO risk_factors (vehicle_age, driver_age, location_risk_level, accident_history, risk_score) VALUES
(4, 41, 'LOW', FALSE, 25),
(6, 36, 'MEDIUM', TRUE, 65),
(5, 38, 'LOW', FALSE, 30),
(3, 34, 'MEDIUM', FALSE, 45),
(4, 39, 'LOW', TRUE, 55),
(5, 37, 'HIGH', FALSE, 70),
(6, 42, 'LOW', FALSE, 20),
(4, 35, 'MEDIUM', TRUE, 68),
(3, 40, 'LOW', FALSE, 28),
(4, 33, 'MEDIUM', FALSE, 42),
(5, 36, 'LOW', TRUE, 52),
(3, 39, 'HIGH', FALSE, 72),
(4, 41, 'LOW', FALSE, 22),
(5, 34, 'MEDIUM', TRUE, 62),
(6, 38, 'LOW', FALSE, 18),
(7, 37, 'MEDIUM', TRUE, 67),
(3, 40, 'LOW', FALSE, 26),
(4, 35, 'HIGH', FALSE, 75),
(3, 39, 'LOW', TRUE, 58),
(4, 34, 'MEDIUM', FALSE, 48),
(5, 36, 'LOW', FALSE, 24),
(5, 33, 'HIGH', TRUE, 78),
(4, 41, 'LOW', FALSE, 29),
(4, 38, 'MEDIUM', FALSE, 44),
(5, 37, 'LOW', TRUE, 54),
(4, 40, 'MEDIUM', FALSE, 46),
(6, 36, 'LOW', FALSE, 21),
(4, 39, 'HIGH', TRUE, 73),
(6, 38, 'LOW', FALSE, 19),
(3, 35, 'MEDIUM', TRUE, 64);


INSERT INTO premium_calculations (quote_id, base_premium, risk_loading, tax, total_premium) VALUES
(1, 7000.00, 800.00, 400.00, 8200.00),
(2, 20000.00, 1800.00, 2000.00, 23800.00),
(3, 3500.00, 300.00, 300.00, 4100.00),
(4, 27000.00, 2500.00, 2000.00, 31500.00),
(5, 5500.00, 600.00, 400.00, 6500.00),
(6, 22500.00, 2500.00, 1500.00, 26500.00),
(7, 2500.00, 200.00, 300.00, 3000.00),
(8, 25000.00, 3000.00, 1800.00, 29800.00),
(9, 10000.00, 1200.00, 800.00, 12000.00),
(10, 23000.00, 2800.00, 1700.00, 27500.00),
(11, 3100.00, 300.00, 300.00, 3700.00),
(12, 21500.00, 2500.00, 1500.00, 25500.00),
(13, 8000.00, 900.00, 600.00, 9500.00),
(14, 37000.00, 4500.00, 2500.00, 44000.00),
(15, 2300.00, 200.00, 300.00, 2800.00),
(16, 17500.00, 2100.00, 1400.00, 21000.00),
(17, 11500.00, 1300.00, 900.00, 13700.00),
(18, 28000.00, 3200.00, 2000.00, 33200.00),
(19, 3700.00, 400.00, 300.00, 4400.00),
(20, 24000.00, 2800.00, 1700.00, 28500.00),
(21, 5900.00, 700.00, 400.00, 7000.00),
(22, 31500.00, 3600.00, 2100.00, 37200.00),
(23, 9200.00, 1100.00, 700.00, 11000.00),
(24, 4200.00, 500.00, 300.00, 5000.00),
(25, 10800.00, 1300.00, 800.00, 12900.00),
(26, 15200.00, 1700.00, 1100.00, 18000.00),
(27, 2800.00, 200.00, 300.00, 3300.00),
(28, 13300.00, 1600.00, 900.00, 15800.00),
(29, 7200.00, 900.00, 500.00, 8600.00),
(30, 15600.00, 1800.00, 1100.00, 18500.00);


INSERT INTO claims (policy_id, claim_number, claim_date, claim_amount, claim_status, description) VALUES
(1, 'CLM001/2026', '2026-05-10', 25000.00, 'PAID', 'Accident damage to front bumper'),
(2, 'CLM002/2026', '2026-03-15', 8500.00, 'APPROVED', 'Theft of side mirror'),
(3, 'CLM003/2026', '2026-06-22', 12000.00, 'UNDER_REVIEW', 'Collision with another vehicle'),
(4, 'CLM004/2026', '2026-04-05', 45000.00, 'PAID', 'Engine damage due to water ingress'),
(5, 'CLM005/2026', '2026-08-12', 8000.00, 'REJECTED', 'Unauthorized modification claim'),
(6, 'CLM006/2026', '2026-11-20', 32000.00, 'PAID', 'Rear end collision damage'),
(7, 'CLM007/2026', '2026-02-14', 4500.00, 'SUBMITTED', 'Scratches on fuel tank'),
(8, 'CLM008/2026', '2026-05-25', 28000.00, 'APPROVED', 'Side panel damage'),
(9, 'CLM009/2026', '2026-07-10', 15000.00, 'PAID', 'Chain and sprocket damage'),
(10, 'CLM010/2026', '2026-09-08', 42000.00, 'UNDER_REVIEW', 'Comprehensive accident repair'),
(11, 'CLM011/2026', '2026-10-20', 6500.00, 'PAID', 'Tyre and rim damage'),
(12, 'CLM012/2026', '2026-01-30', 18500.00, 'APPROVED', 'Dashboard repair'),
(13, 'CLM013/2026', '2026-06-18', 12000.00, 'PAID', 'Handlebar and brake damage'),
(14, 'CLM014/2026', '2026-03-12', 68000.00, 'REJECTED', 'Claim exceeds policy limit'),
(15, 'CLM015/2026', '2026-05-05', 3800.00, 'SUBMITTED', 'Minor scratches'),
(16, 'CLM016/2026', '2026-12-15', 24500.00, 'PAID', 'AC system failure'),
(17, 'CLM017/2026', '2026-08-20', 18000.00, 'APPROVED', 'Exhaust system damage'),
(18, 'CLM018/2026', '2026-02-28', 52000.00, 'PAID', 'Roof damage from tree branch'),
(19, 'CLM019/2026', '2026-04-15', 7800.00, 'UNDER_REVIEW', 'Electrical short circuit'),
(20, 'CLM020/2026', '2026-07-22', 35000.00, 'PAID', 'Front suspension damage'),
(21, 'CLM021/2026', '2026-11-10', 9500.00, 'APPROVED', 'Brake system repair'),
(22, 'CLM022/2026', '2026-09-05', 72000.00, 'PAID', 'Major collision repair'),
(23, 'CLM023/2026', '2026-06-25', 14500.00, 'SUBMITTED', 'Paint scratches'),
(24, 'CLM024/2026', '2026-03-18', 9800.00, 'PAID', 'Rear light assembly'),
(25, 'CLM025/2026', '2026-12-08', 21000.00, 'APPROVED', 'Gearbox repair'),
(26, 'CLM026/2026', '2026-05-14', 28500.00, 'PAID', 'Windshield replacement'),
(27, 'CLM027/2026', '2026-07-19', 6200.00, 'REJECTED', 'Wear and tear damage'),
(28, 'CLM028/2026', '2026-11-16', 23800.00, 'UNDER_REVIEW', 'Cooling system failure'),
(29, 'CLM029/2026', '2026-08-10', 12500.00, 'PAID', 'Headlight assembly'),
(30, 'CLM030/2026', '2026-10-05', 31000.00, 'APPROVED', 'Body panel replacement');


INSERT INTO regions (region_name, region_code) VALUES
('Chennai North', 'CHN-N'),
('Chennai South', 'CHN-S'),
('Chennai Central', 'CHN-C'),
('Chennai West', 'CHN-W'),
('Chennai East', 'CHN-E'),
('Mumbai Suburban', 'MUM-S'),
('Mumbai City', 'MUM-C'),
('Delhi NCR', 'DEL-NCR'),
('Bangalore Urban', 'BLR-U'),
('Bangalore Rural', 'BLR-R'),
('Pune City', 'PUN-C'),
('Pune Rural', 'PUN-R'),
('Hyderabad Urban', 'HYD-U'),
('Hyderabad Rural', 'HYD-R'),
('Kolkata Metro', 'KOL-M'),
('Kolkata Suburban', 'KOL-S'),
('Ahmedabad City', 'AHM-C'),
('Ahmedabad Rural', 'AHM-R'),
('Coimbatore', 'CBE'),
('Madurai', 'MDU'),
('Trichy', 'TRY'),
('Salem', 'SLM'),
('Tirunelveli', 'TNV'),
('Vellore', 'VLR'),
('Kanchipuram', 'KAN'),
('Thiruvallur', 'TVL'),
('Kanyakumari', 'KKI'),
('Thanjavur', 'TJU'),
('Dindigul', 'DIN'),
('Erode', 'ERO');


INSERT INTO reports (report_type, generated_by) VALUES
('Daily Premium Collection', 1),
('Monthly Claims Summary', 1),
('Policy Expiration Report', 5),
('Agent Performance Report', 1),
('Customer Acquisition Report', 15),
('Risk Analysis Report', 1),
('Regional Premium Report', 5),
('Claims Settlement Ratio', 1),
('Vehicle Type Analysis', 15),
('Customer Retention Report', 1),
('Premium Outstanding Report', 5),
('High Risk Customers', 1),
('Top Performing Agents', 15),
('Policy Renewal Pending', 1),
('Geographic Risk Report', 5),
('Claim Frequency Report', 1),
('Fraud Detection Report', 15),
('Premium Leakage Report', 1),
('Customer Satisfaction', 5),
('Market Share Analysis', 1),
('Loss Ratio Report', 15),
('Reinsurance Report', 1),
('Audit Trail Report', 5),
('Compliance Report', 1),
('Business Growth Report', 15),
('Portfolio Analysis', 1),
('Agent Commission Report', 5),
('Customer Segmentation', 1),
('Risk Pool Analysis', 15),
('Financial Summary Report', 1);

```

## Data Analysis

1. List all tables in the database.
```sql
show tables;
```

2. Show customer names (VARCHAR), IDs (INT), and DOB (DATE) for customers born after 1990.
``` sql
select customer_id, first_name, last_name, dob
from customers
where dob > '1990-12-31';
```

3. Add a column no_claim_bonus DECIMAL(5,2) to the policies table.
```sql
alter table policies
add no_claim_bonus decimal(5,2);
desc policies;
```

4. Drop the no_claim_bonus column you just added.
```sql
alter table policies
drop column no_claim_bonus;
```

5. Insert 3 new claims for policy_id = 1.
```sql
insert into claims (policy_id, claim_number, claim_date, claim_amount, claim_status) values
(1, 'C101', CURDATE(), 5000, 'SUBMITTED'),
(1, 'C102', CURDATE(), 7000, 'SUBMITTED'),
(1, 'C103', CURDATE(), 3000, 'SUBMITTED');
select * from claims;
```

6. Update all RENEWAL_PENDING policies to status 'EXPIRED'.
```sql
update policies
set status = 'EXPIRED'
where status = 'RENEWAL_PENDING';
select * from policies;
```

7. Delete all claims for BLOCKED users.
```sql
delete c
from claims c
join policies p on c.policy_id = p.policy_id
join users u on p.issued_by = u.user_id
where u.status = 'BLOCKED';
```

8. Update premium_amount by 10% for all Comprehensive policies.
```sql
update policies
set premium_amount = premium_amount * 1.10
where policy_type = 'Comprehensive';
select * from policies;
```

9. List all active customers with their vehicle colors.
```sql
select c.first_name, c.last_name, v.color
from customers c
join vehicles v on c.customer_id = v.customer_id;
```

10. Find total premium, average premium, and policy count by policy_type for agents who issued >5 policies.
```sql
select 
	p.policy_type, 
    sum(p.premium_amount) as total_premium, 
    avg(p.premium_amount) as avg_premium, 
    count(p.policy_type) as policy_type 
from policies p 
join users u on p.issued_by=u.user_id 
where role='agent' 
group by p.policy_type 
having policy_type > 5;
```

11. Show cities with more than 2 customers having claims.
```sql
select c.city
from customers c
join policies p on c.customer_id = p.customer_id
join claims cl on p.policy_id = cl.policy_id
group by c.city
having count(distinct c.customer_id) > 2;
```

12. Show all customers and their policies (including customers without policies).
```sql
select c.*, p.policy_id
from customers c
left join policies p on c.customer_id = p.customer_id;
```

13. List policies with customer name, vehicle model, and issuing agent username.
```sql
select 
    p.policy_number,
    c.first_name,
    c.last_name,
    v.model as vehicle_model,
    u.username as issuing_agent
from policies p
join customers c on p.customer_id = c.customer_id
join vehicles v on p.vehicle_id = v.vehicle_id
join users u on p.issued_by = u.user_id
where u.role = 'AGENT';
```

14. Find customers who have paid above-average premiums.
```sql
select
    c.customer_id,
    c.first_name,
    c.last_name,
    pc.total_premium
from customers c
join quotes q on c.customer_id = q.customer_id
join premium_calculations pc on q.quote_id = pc.quote_id
where pc.total_premium > (select avg(total_premium) from premium_calculations );
```

15. Show agents who issued more policies than average agent.
```sql
select u.user_id, u.username, COUNT(p.policy_id) as policy_count
from users u
join policies p on u.user_id = p.issued_by
where u.role = 'AGENT'
group by u.user_id, u.username
having count(p.policy_id) > (
    select avg(policy_count)
    from (
        select count(policy_id) as policy_count
        from policies
        group by issued_by
    ) as avg_table
);
```

16. Categorize risk_scores: >70=HIGH, 40-70=MEDIUM, <40=LOW using CASE.
```sql
select risk_id, risk_score,
    case
        when risk_score > 70 then 'HIGH'
        when risk_score between 40 and 70 then 'MEDIUM'
        else 'LOW'
    end as risk_category
from risk_factors;
```

17. Find black or red vehicles registered between 2021-2023 from Chennai.
```sql
select
    v.vehicle_id,
    v.vehicle_number,
    v.vehicle_type,
    v.registration_date,
    c.city
from vehicles v
join customers c on v.customer_id = c.customer_id
where v.color in ('Aurora black', 'candy red')
and v.registration_date between '2021-01-01' and '2023-12-31'
and c.city = 'Chennai';
```

18. Write transaction to approve claim #1 and increase policy premium by 5%.
```sql
start transaction;
update claims
set claim_status = 'APPROVED'
where claim_id = 1;

update policies
set premium_amount = premium_amount * 1.05
where policy_id = (
    select policy_id 
    from claims 
    where claim_id = 1
);
select * from claims;
select * from policies;
```

19. Create VIEW showing active policies with customer and vehicle details.
```sql
create view active_policy_details as
select
    p.policy_id, 
    p.policy_number, 
    c.first_name, 
    c.last_name,
    v.vehicle_number,
    v.model,
    p.start_date,
    p.end_date,
    p.premium_amount
from policies p
join customers c on p.customer_id = c.customer_id
join vehicles v on p.vehicle_id = v.vehicle_id
where p.status = 'ACTIVE';

select * from active_policy_details;
```

20. Write stored procedure to generate quote taking customer_id and premium as input.
```sql
DELIMITER $$

create procedure generate_quote (
    in cust_id int,
    in premium decimal (10,2)
)
begin
    insert into quotes (customer_id, premium_amount, created_at)
    values (cust_id, premium, NOW());
end $$

DELIMITER ;

call generate_quote(1, 5000);
select * from quotes;
```

21. Create BEFORE INSERT trigger on claims to auto-set claim_status='SUBMITTED'.
``` sql
delimiter $$

create trigger before_insert_claim
before insert on claims
for each row
begin
    set new.claim_status = 'submitted';
end $$

delimiter ;

insert into claims (policy_id, claim_number, claim_date, claim_amount)
values (1, 'c200', curdate(), 5000);
select * from claims;
```

22. Create AFTER UPDATE trigger on policies to log status changes.
``` sql
delimiter $$

create trigger after_policy_update
after update on policies
for each row
begin
    insert into reports (report_type, generated_by)
    values ('policy status changed', new.issued_by);
end $$

delimiter ;
```

23. Rank policies by premium_amount within each customer.
```sql
select 
    policy_id,
    customer_id,
    premium_amount,
    rank() over (partition by customer_id order by premium_amount desc) as rank_no
from policies;
```

24. Show next policy expiration date for each customer using LEAD().
``` sql
select 
    customer_id,
    policy_id,
    end_date,
    lead(end_date) over (partition by customer_id order by end_date) as next_expiry
from policies;
```

25. Create INDEX on policies(status, start_date) for faster status queries.
``` sql
create index idx_policy_status_date
on policies(status, start_date);
show index from policies;
```

26. Find duplicate vehicle engine_numbers across different customers.
``` sql
select engine_number
from vehicles
group by engine_number
having count(distinct customer_id) > 1;
```
