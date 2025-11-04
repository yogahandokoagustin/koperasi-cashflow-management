flowchart TD
    Entry[User Entry] --> AuthOptions{Choose Auth}
    AuthOptions --> SignIn[Sign In]
    AuthOptions --> SignUp[Sign Up]
    SignIn --> SignInProcess[Process Sign In]
    SignUp --> SignUpProcess[Process Sign Up]
    SignInProcess -->|Success| AuthSuccess
    SignInProcess -->|Fail| Entry
    SignUpProcess -->|Success| AuthSuccess
    SignUpProcess -->|Fail| Entry
    AuthSuccess[Authentication Success] --> Dashboard[Dashboard]
    Dashboard --> ModuleSelection{Select Module}
    ModuleSelection --> SalesPurchases[Sales and Purchases]
    ModuleSelection --> Cashflow[Cashflow Tracking]
    ModuleSelection --> Reports[Financial Reports]
    ModuleSelection --> UserMgmt[User Management]
    SalesPurchases --> SalesOptions{Transaction Type}
    SalesOptions --> NewSale[New Sale]
    SalesOptions --> NewPurchase[New Purchase]
    NewSale --> ValidateSale[Validate Input]
    ValidateSale --> CreateSale[Create Sale]
    CreateSale --> UpdateCashflowSale[Update Cashflow]
    UpdateCashflowSale --> Dashboard
    NewPurchase --> ValidatePurchase[Validate Input]
    ValidatePurchase --> CreatePurchase[Create Purchase]
    CreatePurchase --> UpdateCashflowPurchase[Update Cashflow]
    UpdateCashflowPurchase --> Dashboard
    Cashflow --> ViewCashflow[View Cashflow Log]
    ViewCashflow --> Dashboard
    Reports --> ReportOptions{Select Report Type}
    ReportOptions --> CashFlowReport[Cash Flow Statement]
    ReportOptions --> IncomeStatement[Income Statement]
    ReportOptions --> BalanceSheet[Balance Sheet]
    ReportOptions --> SHUReport[SHU Distribution]
    CashFlowReport --> Dashboard
    IncomeStatement --> Dashboard
    BalanceSheet --> Dashboard
    SHUReport --> Dashboard
    UserMgmt --> ManageUsers[Manage Users]
    ManageUsers --> Dashboard