This document outlines the compliance requirements with credible sources.

The Nepal Compliance extension built on top of the HRMS app provides Nepal-specific payroll and HR features. It includes salary structures, salary slip processing, payroll batch submission, income tax slabs, BS calendar-based leave allocation, employee benefit claims, and default leave types.

> **Note:**  For payroll processing, the **Revised Salary** field in the Employee doctype must be filled. If it is not filled, the system will fall back to **CTC**.

---

### 1. Salary Components

Upon installation of Nepal Compliance, all required salary components are automatically created along with predefined formulas.

#### Earning Components (with formulas)
- Basic Salary  
- Other Allowance  
- Gratuity  
- Provident Fund Employer  
- Employer’s Contribution SSF  

#### Deduction Components (with formulas)
- Income Tax Unmarried  
- Income Tax Married  
- Provident Fund Employee  
- Provident Fund Employer Deduction  
- Gratuity Deduction  
- Employee’s Contribution SSF  
- Employer’s Contribution SSF Deduction  
- Social Security Tax  

#### Components without formulas (manual input required)
- Overtime  
- Earning Adjustment  
- Deduction Adjustment  
- Insurance  
- CIT  
- Leave and Late Deduction  

> These components must be filled manually if required. Based on these values, taxable salary and income tax are auto calculated.

---

### 2. Salary Structure Configuration

Nepal Compliance generates four salary structures per company based on:

- **Compliance Type**
  - EPF (Employee Provident Fund)
  - SSF (Social Security Fund)

- **Marital Status**
  - Unmarried
  - Married

#### Purpose
- **Compliance Type** determines employer contributions and deductions  
- **Marital Status** determines the applicable income tax slab  

#### Naming Pattern
Salary Structure {Marital Status} - {Compliance Type} - {Company Name}


#### Creation
- Automatically created during installation  
- Can also be generated manually using the **"Generate Salary Structure"** button in the Salary Component list view  

---

### 3. Payroll Flow

Nepal Compliance overrides key HRMS DocTypes related to salary processing.

#### Custom Salary Slip (`CustomSalarySlip`)
- Allows submission even if **net pay is negative** (with a warning)
- Prevents duplicate emails during:
  - Batch runs  
  - When `frappe.flags.via_payroll_entry = True`  

---

#### Custom Payroll Entry (`CustomPayrollEntry`)

##### a. Batch Submission Routing
- Payroll runs with more than **30 salary slips** are automatically queued as background jobs  
- Prevents HTTP timeout issues  

##### b. Error-Tolerant Processing
- Individual salary slip failures are:
  - Logged  
  - Skipped  
- A single failure does not stop the entire batch  

---

#### Post Processing
- Accrual journal entry and email are executed **once after all slips are processed**  
- Only **successfully submitted slips** are considered  

---

#### Bank Entry Override
- If total net salary is **zero**:
  - Journal entry creation is skipped  
  - A message is shown instead of raising an error  

---

### Tax Calculation Methods

Nepal Compliance supports two methods:

#### a. Variable-Based Tax (Recommended)
- Uses **TDS as a Salary Component**  
- Reads **Income Tax Slab DocType at runtime**  
- Provides detailed tax breakdown in the Salary Slip  

**Requirements:**
- Income Tax Slab must be **submitted**  
- Must be selected when assigning a salary structure to an employee  

---

#### b. Formula-Based Tax
- Uses:
  - Income Tax Married  
  - Income Tax Unmarried  
- Tax is calculated using hardcoded piecewise Python formulas in each component  

---

### 4. Leave Type and Leave Allocation (BS Calendar)

Upon installation, the following leave types are automatically created:

- Annual Home Leave  
- Annual Sick Leave  

These are:
- Carry-forward enabled  
- Encashable  
- Earned leave types  

---

#### Configuration Requirements

To enable BS monthly leave allocation:

1. Enable **Allocate Leave on Start of BS Month**  
2. Set **BS Monthly Allocation Amount > 0**  
3. Ensure **Is Earned Leave is unchecked**  

---

#### Automatic Allocation
- On the **1st day of each BS month**, leave is automatically allocated  
- Allocation amount is based on the **BS Monthly Allocation field**  

---

#### Manual Allocation

HR Users and HR Managers can use the **"Allocate Monthly Leave (BS)"** button in the Leave Allocation list view.

#### Permissions:
- **HR Role**
  - Can allocate only on the **1st day of the BS month**  
- **HR Manager Role**
  - Can allocate on any day with proper dialog message before confirmation 

---

#### Safeguards
- Prevents duplicate allocations  
- Ensures allocations do not exceed:
  - **Maximum Leave Allocation Allowed per Leave Period**  
- All changes are recorded in the **Leave Ledger Entry DocType**  

---

### 5. Employee Benefits and Festival Allowance

#### Custom Salary Structure
The custom salary structure extends HRMS behavior to:
- Allow saving without requiring a `max_benefit` value  
- Support flexible benefit configurations  

---

#### Festival Allowance Component

Created automatically with:
- `is_flexible_benefit = 1`  
- `pay_against_benefit_claim = 1`  

#### Behavior
- Not included in the regular monthly salary slip  
- Paid only when a claim is submitted and approved  

---

#### How to Claim

1. Create an **Employee Benefit Claim**  
2. Enable **"Claim as Festival Allowance"**  
3. Submit for approval  

---

#### Calculation Logic

Festival allowance is calculated based on the employee's duration of service: Months Worked = (year_diff × 12) + month_diff,
Adjustment: subtract 1 if claim_date.day < date_of_joining.day


---

#### Restrictions
- Only **one festival allowance claim per payroll period** is allowed  
- Validation is done using:
  - `claim_date`
  - `payroll_period.start_date`
  - `payroll_period.end_date`  

---

This setup ensures accurate, compliant, and efficient payroll processing aligned with Nepal regulations.
