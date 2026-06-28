# Bank-Management-Application
To design and implement a C++ based Bank Management Application that simulates core banking operations using object-oriented programming and file handling.

## 2. Users and Usage Scenarios

**Target Users**: Bank customers who need to manage their personal accounts and perform basic banking operations.

**Core Usage Scenarios**:
- Customers register and log in to access their accounts
- Customers deposit or withdraw money from their accounts
- Customers check account balance and review transaction history

## 3. Page Structure and Functional Description

### Page Hierarchy

```
Bank Management Application
├── Registration Page
├── Login Page
├── Dashboard
│   ├── Account Balance Display
│   ├── Deposit Function
│   ├── Withdraw Function
│   └── Transaction History
```

### 3.1 Registration Page

**Purpose**: Allow new customers to create an account.

**Functionality**:
- Input fields for customer information (username, password, email, full name)
- Submit button to create account
- Link to login page for existing users
- Display registration success message upon completion

### 3.2 Login Page

**Purpose**: Allow registered customers to access their accounts.

**Functionality**:
- Input fields for username and password
- Submit button to authenticate and log in
- Link to registration page for new users
- Display error message for invalid credentials

### 3.3 Dashboard

**Purpose**: Central hub for all banking operations after successful login.

#### 3.3.1 Account Balance Display

**Functionality**:
- Display current account balance
- Show account holder name
- Display account number or identifier

#### 3.3.2 Deposit Function

**Functionality**:
- Input field for deposit amount
- Submit button to process deposit
- Update account balance after successful deposit
- Record deposit transaction with timestamp
- Display confirmation message

#### 3.3.3 Withdraw Function

**Functionality**:
- Input field for withdrawal amount
- Submit button to process withdrawal
- Update account balance after successful withdrawal
- Record withdrawal transaction with timestamp
- Display confirmation message

#### 3.3.4 Transaction History

**Functionality**:
- Display list of all transactions (deposits and withdrawals)
- Show transaction type, amount, and timestamp for each entry
- Sort transactions by date (most recent first)
- Display empty state when no transactions exist

## 4. Business Rules and Logic

### 4.1 Account Registration Rules

- Username must be unique across all customers
- Password must meet minimum security requirements
- New accounts start with zero balance
- Each customer can only register one account

### 4.2 Authentication Rules

- Customers must log in to access dashboard
- Invalid credentials prevent access to banking functions
- Session maintains login state during usage

### 4.3 Deposit Rules

- Deposit amount must be positive number
- Deposit amount is added to current account balance
- Each deposit creates a transaction record

### 4.4 Withdrawal Rules

- Withdrawal amount must be positive number
- Withdrawal amount cannot exceed current account balance
- Withdrawal amount is subtracted from current account balance
- Each withdrawal creates a transaction record

### 4.5 Data Persistence Rules

- Customer account data stored in Supabase backend
- Account balance updated in real-time after each transaction
- Transaction history stored permanently for each customer
- Data persists across login sessions

## 5. Exceptions and Boundary Cases

| Scenario | Handling |
|----------|----------|
| Registration with existing username | Display error message, prevent account creation |
| Login with incorrect credentials | Display error message, deny access |
| Deposit with non-numeric or negative amount | Display error message, reject transaction |
| Withdraw amount exceeds balance | Display error message, reject transaction |
| Withdraw with non-numeric or negative amount | Display error message, reject transaction |
| Network connection failure during transaction | Display error message, do not update balance |
| Empty transaction history | Display message indicating no transactions |

## 6. Acceptance Criteria

1. Customer registers a new account with username, password, email, and full name
2. Customer logs in using registered credentials
3. Customer views account balance on dashboard
4. Customer deposits money and sees updated balance
5. Customer withdraws money and sees updated balance
6. Customer views transaction history showing all deposits and withdrawals

## 7. Out of Scope for Current Release

- Transfer money between customer accounts
- Multiple account types (savings, checking)
- Interest calculation
- Account statements or reports
- Password reset or recovery
- Admin panel for bank staff
- Loan management
- Credit card services
- Bill payment functionality
- Mobile app version
- Multi-currency support
- Account closure
- Customer profile editing after registration
- Two-factor authentication
- Email notifications for transactions
