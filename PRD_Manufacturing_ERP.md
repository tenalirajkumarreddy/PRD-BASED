# Product Requirements Document (PRD) - Version 2
## Manufacturing ERP System with Multi-Warehouse Support

**Version:** 2.0  
**Date:** April 2025  
**Author:** Business Owner  
**Purpose:** Multi-warehouse manufacturing ERP with customer-shop hierarchy

---

## 1. Executive Summary

### 1.1 Project Overview
Build a multi-warehouse Manufacturing ERP system where:
- Each warehouse operates independently with isolated data
- Customers are identified by phone number and belong to ONE warehouse
- Customers can have multiple shops (stores), but UX optimized for single-shop customers
- Shops have configurable types, location coordinates, GST, and opening balances
- Only one active order per shop at any time
- Inventory can be transferred between warehouses with approval workflow
- Staff can belong to multiple warehouses with role-based switching

### 1.2 System Architecture
```
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚                    SUPER ADMIN                               â”‚
â”‚              (Full access to ALL warehouses)                â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                            â”‚
        â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¼â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
        â–¼                   â–¼                   â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”   â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”   â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  Warehouse A  â”‚   â”‚  Warehouse B  â”‚   â”‚  Warehouse C  â”‚
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤   â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤   â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚ â€¢ Inventory   â”‚   â”‚ â€¢ Inventory   â”‚   â”‚ â€¢ Inventory   â”‚
â”‚ â€¢ Customers   â”‚   â”‚ â€¢ Customers   â”‚   â”‚ â€¢ Customers   â”‚
â”‚   - Shops     â”‚   â”‚   - Shops     â”‚   â”‚   - Shops     â”‚
â”‚ â€¢ Orders      â”‚   â”‚ â€¢ Orders      â”‚   â”‚ â€¢ Orders      â”‚
â”‚ â€¢ Staff       â”‚   â”‚ â€¢ Staff       â”‚   â”‚ â€¢ Staff       â”‚
â”‚ â€¢ Production  â”‚   â”‚ â€¢ Production  â”‚   â”‚ â€¢ Production  â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜   â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜   â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
        â”‚                   â”‚                   â”‚
        â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¼â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                            â”‚
                    â”Œâ”€â”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”€â”
                    â”‚  Transfers    â”‚
                    â”‚ (with approvalâ”‚
                    â”‚   workflow)   â”‚
                    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

### 1.3 Key Features
1. **Warehouse Isolation** - Complete data separation per warehouse
2. **Phone-based Customer Auth** - OTP login with phone number
3. **Customer-Shop Hierarchy** - 1 customer : N shops
4. **Shop Configurability** - Types, location, GST, opening balance
5. **Single Active Order** - Max 1 order per shop at a time
6. **Inventory Transfer** - Inter-warehouse with approval workflow
7. **Multi-warehouse Staff** - Dropdown to switch between assigned warehouses

---

## 2. Technical Architecture

### 2.1 Stack
- **Backend:** Python 3.11+, FastAPI, PostgreSQL 15+, SQLAlchemy 2.0+
- **Frontend:** React 18+, TypeScript, Material-UI v5+
- **Mobile:** React Native (for customer app + staff)
- **Auth:** JWT tokens + OTP (Twilio/similar for SMS)
- **Maps:** Google Maps API for geocoding/address autocomplete
- **File Storage:** AWS S3 or local storage for images
- **Infrastructure:** Docker + Docker Compose

### 2.2 Multi-Tenancy Approach
- **Database:** Single database with warehouse_id FK on all tables
- **Row-level Security:** All queries filtered by warehouse_id
- **Exception:** Super Admin queries include warehouse_id filter optionally

---

## 3. Core Data Models

### 3.1 Warehouse
```python
class Warehouse:
    id: UUID (PK)
    code: str (unique, e.g., "WH001")
    name: str
    address: text
    phone: str
    email: str
    is_active: bool
    created_at: datetime
    updated_at: datetime
    
    # Manager assignment
    manager_ids: List[UUID]  # Users who can manage this warehouse
```

### 3.2 User (Staff) - Updated for Multi-Warehouse
```python
class User:
    id: UUID (PK)
    email: str (unique)
    phone: str (unique, for login)
    hashed_password: str (optional, for non-OTP login)
    first_name: str
    last_name: str
    
    # Multi-warehouse support
    warehouse_assignments: List[WarehouseAssignment]
    
    # Current selected warehouse (for session)
    current_warehouse_id: UUID (FK, nullable)
    
    # Role (global or per-warehouse - TBD in roles discussion)
    role: Enum[ADMIN, MANAGER, AGENT, WAREHOUSE_STAFF, ACCOUNTANT]
    
    is_super_admin: bool  # Can see ALL warehouses
    is_active: bool
    created_at: datetime
    updated_at: datetime

class WarehouseAssignment:
    id: UUID (PK)
    user_id: UUID (FK)
    warehouse_id: UUID (FK)
    role: Enum  # Role specific to this warehouse
    assigned_at: datetime
    is_primary: bool  # Default warehouse for user
```

### 3.3 Shop Type (Admin Configurable)
```python
class ShopType:
    id: UUID (PK)
    name: str  # e.g., "Retail", "Restaurant", "Wholesale"
    description: text
    icon: str (optional, emoji or icon name)
    is_active: bool
    created_by: UUID (FK -> Admin)
    created_at: datetime
```

### 3.4 Customer
```python
class Customer:
    id: UUID (PK)
    warehouse_id: UUID (FK)  # Customer belongs to ONE warehouse
    
    # Phone-based identification
    phone: str (unique per warehouse, indexed)
    country_code: str (e.g., "+91")
    
    # Profile
    name: str
    email: str (optional)
    
    # Metadata
    created_by: UUID (FK -> User)
    created_at: datetime
    updated_at: datetime
    is_active: bool
    
    # Computed
    total_outstanding: Decimal  # Sum of all shop balances
    shop_count: int
    
    # Relationships
    shops: List[Shop]

class CustomerAuth:
    id: UUID (PK)
    customer_id: UUID (FK)
    phone: str
    otp_code: str (hashed)
    otp_expires_at: datetime
    attempts: int
    verified: bool
    created_at: datetime
```

### 3.5 Shop (Store)
```python
class Shop:
    id: UUID (PK)
    customer_id: UUID (FK -> Customer)
    warehouse_id: UUID (FK -> Warehouse)
    
    # Basic Info
    name: str  # Shop name
    shop_type_id: UUID (FK -> ShopType)
    
    # Contact
    phone: str (optional, if different from customer)
    
    # GST/Tax
    gst_number: str (optional)
    tax_id: str (optional)
    
    # Address & Location
    address_line1: str
    address_line2: str (optional)
    landmark: str (optional)
    city: str
    state: str
    postal_code: str
    country: str (default: "India")
    
    # Coordinates (for map)
    latitude: Decimal
    longitude: Decimal
    
    # Financial
    opening_balance: Decimal  # Can be positive (credit) or negative (outstanding)
    balance_type: Enum[CREDIT, OUTSTANDING]  # CREDIT = customer prepaid, OUTSTANDING = owes us
    current_balance: Decimal  # Running balance
    
    # Media
    photos: List[ShopPhoto]
    
    # Status
    is_active: bool
    is_verified: bool
    
    # Order constraint
    has_active_order: bool  # True if shop has order not yet delivered
    active_order_id: UUID (FK, nullable)
    
    created_at: datetime
    updated_at: datetime

class ShopPhoto:
    id: UUID (PK)
    shop_id: UUID (FK)
    url: str
    thumbnail_url: str
    caption: str (optional)
    is_primary: bool
    uploaded_at: datetime
```

### 3.6 Order (Shop-level)
```python
class Order:
    id: UUID (PK)
    order_number: str (unique, format: ORD-{warehouse_code}-{YYYYMMDD}-{####})
    warehouse_id: UUID (FK)
    
    # Customer & Shop
    customer_id: UUID (FK)
    shop_id: UUID (FK)  # Order belongs to specific shop
    
    # Order Status Flow
    status: Enum[
        DRAFT,           # Created, not yet confirmed
        CONFIRMED,       # Confirmed by agent/manager
        IN_PRODUCTION,   # Linked to production
        READY,           # Production complete
        OUT_FOR_DELIVERY,# Dispatched
        DELIVERED,       # Completed
        CANCELLED        # Cancelled
    ]
    
    # Dates
    order_date: datetime
    required_date: date (optional)
    confirmed_at: datetime (optional)
    delivered_at: datetime (optional)
    
    # Financial
    subtotal: Decimal
    tax_amount: Decimal
    discount_amount: Decimal
    total_amount: Decimal
    paid_amount: Decimal
    balance_amount: Decimal  # Computed: total - paid
    
    # Tracking
    notes: text
    delivery_notes: text
    
    # Modification tracking (customer can modify before delivery)
    last_modified_at: datetime
    last_modified_by: UUID (FK -> User, optional)
    is_modifiable: bool  # True until DELIVERED status
    
    created_by: UUID (FK -> User)  # Agent who created
    created_at: datetime
    updated_at: datetime

class OrderLine:
    id: UUID (PK)
    order_id: UUID (FK)
    product_id: UUID (FK)
    quantity: int
    unit_price: Decimal
    discount_percent: Decimal
    line_total: Decimal
    
    # Production link
    production_order_id: UUID (FK, optional)
    
    # Modification tracking
    is_modified: bool
    original_quantity: int (optional)
    
    created_at: datetime
    updated_at: datetime

class OrderStatusHistory:
    id: UUID (PK)
    order_id: UUID (FK)
    from_status: Enum
    to_status: Enum
    changed_by: UUID (FK -> User)
    changed_at: datetime
    notes: text
```

### 3.7 Inventory (Per Warehouse)
```python
class Product:
    id: UUID (PK)
    warehouse_id: UUID (FK)
    sku: str (unique per warehouse)
    name: str
    description: text
    category: str
    type: Enum[RAW_MATERIAL, WIP, FINISHED_GOOD]
    unit_of_measure: str
    reorder_level: int
    reorder_quantity: int
    standard_cost: Decimal
    selling_price: Decimal
    is_active: bool
    created_at: datetime

class Inventory:
    id: UUID (PK)
    warehouse_id: UUID (FK)
    product_id: UUID (FK)
    location: str
    quantity_on_hand: int
    quantity_reserved: int  # For orders/production
    quantity_available: int  # Computed
    last_counted_at: datetime

class InventoryTransaction:
    id: UUID (PK)
    warehouse_id: UUID (FK)
    product_id: UUID (FK)
    type: Enum[RECEIPT, ISSUE, ADJUSTMENT, TRANSFER_OUT, TRANSFER_IN, PRODUCTION]
    quantity: int
    reference_type: str
    reference_id: UUID
    notes: text
    created_by: UUID (FK)
    created_at: datetime
```

### 3.8 Inter-Warehouse Transfer
```python
class WarehouseTransfer:
    id: UUID (PK)
    transfer_number: str (unique, e.g., "TRF-001-002-20250414-001")
    
    # Warehouses
    from_warehouse_id: UUID (FK -> Warehouse)
    to_warehouse_id: UUID (FK -> Warehouse)
    
    # Status workflow
    status: Enum[
        DRAFT,
        PENDING_APPROVAL,  # Awaiting destination manager approval
        APPROVED,          # Destination manager approved
        REJECTED,          # Destination manager rejected
        IN_TRANSIT,
        COMPLETED,
        CANCELLED
    ]
    
    # Users
    requested_by: UUID (FK -> User)  # Source warehouse manager/staff
    approved_by: UUID (FK -> User, optional)  # Destination warehouse manager
    approved_at: datetime (optional)
    rejected_by: UUID (FK -> User, optional)
    rejected_at: datetime (optional)
    rejection_reason: text (optional)
    
    # Items
    transfer_lines: List[WarehouseTransferLine]
    
    # Dates
    requested_at: datetime
    expected_completion: datetime (optional)
    completed_at: datetime (optional)
    
    # Approval workflow optimization
    auto_approved: bool  # True if same manager for both warehouses
    
    created_at: datetime
    updated_at: datetime

class WarehouseTransferLine:
    id: UUID (PK)
    transfer_id: UUID (FK)
    product_id: UUID (FK)
    quantity: int
    notes: text
    
    # Tracking
    quantity_shipped: int (optional)
    quantity_received: int (optional)
    
    created_at: datetime
```

---

## 4. Feature Requirements

### 4.1 Authentication & Authorization

**AUTH-001: Staff Login (Multi-Warehouse)**
- **Story:** As staff, I want to login and select my warehouse
- **Acceptance Criteria:**
  - Login with phone/email + password OR phone + OTP
  - After login, if user assigned to multiple warehouses:
    - Show warehouse selection dropdown
    - Default to primary warehouse
    - Can switch anytime from header dropdown
  - If assigned to one warehouse: auto-select
  - All data filtered by selected warehouse
  - Super Admin sees ALL warehouses in dropdown + "All Warehouses" option
- **API:** 
  - `POST /api/v1/auth/login`
  - `GET /api/v1/users/me/warehouses`
  - `POST /api/v1/users/switch-warehouse`
- **UI:** Login page, Header warehouse selector

**AUTH-002: Customer Login (Phone + OTP)**
- **Story:** As customer, I want to login with my phone number
- **Acceptance Criteria:**
  - Enter phone number (with country code)
  - Receive 6-digit OTP via SMS
  - Enter OTP to verify
  - Auto-create account if phone not exists (optional setting)
  - Resend OTP after 60 seconds
  - Max 3 attempts, then rate limit 15 minutes
- **API:**
  - `POST /api/v1/auth/customer/send-otp`
  - `POST /api/v1/auth/customer/verify-otp`
- **UI:** Customer app login screen

**AUTH-003: Super Admin Access**
- **Story:** As super admin, I want to manage all warehouses
- **Acceptance Criteria:**
  - Dashboard shows summary of ALL warehouses
  - Can drill down to specific warehouse
  - Can transfer anything between warehouses
  - Can see cross-warehouse reports
  - Can create/edit warehouses
- **API:** All admin endpoints with `all_warehouses` flag
- **UI:** Super admin dashboard

---

### 4.2 Warehouse Management

**WH-001: Create Warehouse**
- **Story:** As super admin, I want to create new warehouses
- **Acceptance Criteria:**
  - Form: code, name, address, phone, email
  - Code must be unique (3-5 chars, uppercase)
  - Auto-generate code if empty (WH001, WH002...)
  - Assign managers during creation
- **API:** `POST /api/v1/warehouses`
- **UI:** Warehouse management page

**WH-002: Warehouse List**
- **Story:** As super admin, I want to see all warehouses
- **Acceptance Criteria:**
  - List with code, name, manager count, status
  - Filter by status
  - Quick actions: edit, deactivate, view details
- **API:** `GET /api/v1/warehouses`
- **UI:** Warehouse grid

**WH-003: Assign Staff to Warehouse**
- **Story:** As super admin/manager, I want to assign staff to warehouses
- **Acceptance Criteria:**
  - Select user, select warehouse, set role
  - Mark as primary warehouse
  - User can belong to multiple warehouses
  - Can remove assignment (except if only one warehouse)
- **API:** `POST /api/v1/warehouses/{id}/assign-staff`
- **UI:** Staff assignment modal

---

### 4.3 Shop Type Management

**ST-001: Create Shop Type**
- **Story:** As admin, I want to define shop types
- **Acceptance Criteria:**
  - Form: name, description, icon (emoji picker)
  - Examples: Retail ðŸª, Restaurant ðŸ½ï¸, Wholesale ðŸ“¦
  - Name must be unique
- **API:** `POST /api/v1/shop-types`
- **UI:** Shop type management page

**ST-002: Shop Type List**
- **Story:** As admin, I want to manage shop types
- **Acceptance Criteria:**
  - Grid with name, description, icon, usage count
  - Can edit, deactivate (not delete if in use)
- **API:** `GET /api/v1/shop-types`
- **UI:** Shop type list

---

### 4.4 Customer Management

**CUST-001: Create Customer with Shop**
- **Story:** As agent, I want to add new customer with their shop
- **Acceptance Criteria:**
  - Step 1: Enter customer phone
    - Check if exists in warehouse (show existing if found)
    - If new: enter name, email
  - Step 2: Add shop details
    - Name, shop type (dropdown)
    - GST number (optional)
    - Address with PINPOINT button
    - When PINPOINT clicked:
      - Open map modal
      - User drops pin OR uses current location
      - Fetch coordinates
      - Auto-fill address fields from reverse geocoding
    - Photos (up to 5, with primary selection)
    - Opening balance (amount + type: credit/outstanding)
  - Must have at least 1 shop
  - Customer created in current warehouse context
- **API:** 
  - `POST /api/v1/customers` (with embedded shop)
  - `POST /api/v1/utils/geocode-reverse` (get address from coordinates)
- **UI:** Customer creation wizard

**CUST-002: Customer List**
- **Story:** As staff, I want to see all customers in my warehouse
- **Acceptance Criteria:**
  - Filter by: phone, name, shop count, total outstanding
  - Sort by: name, outstanding amount, created date
  - Quick view: shops count, total outstanding
  - Actions: view details, edit, add shop
- **API:** `GET /api/v1/customers`
- **UI:** Customer grid

**CUST-003: Customer Detail View**
- **Story:** As staff, I want to see customer full details
- **Acceptance Criteria:**
  - Customer info: name, phone, email
  - All shops listed with:
    - Name, type, address
    - Outstanding balance
    - Active order status
    - Photo thumbnails
  - Order history across all shops
  - Payment history
  - Total outstanding summary
- **API:** `GET /api/v1/customers/{id}`
- **UI:** Customer detail page

**CUST-004: Add Shop to Existing Customer**
- **Story:** As agent, I want to add another shop for existing customer
- **Acceptance Criteria:**
  - Same form as shop creation in CUST-001
  - Validate max shops limit (configurable, default 10)
  - Update customer total outstanding
- **API:** `POST /api/v1/customers/{id}/shops`
- **UI:** "Add Shop" button on customer detail

**CUST-005: Edit Shop**
- **Story:** As staff, I want to update shop details
- **Acceptance Criteria:**
  - Edit: name, type, address, coordinates, GST, photos
  - Cannot edit opening balance after transactions
  - Track modification history
- **API:** `PUT /api/v1/shops/{id}`
- **UI:** Shop edit modal

**CUST-006: Update Shop Balance**
- **Story:** As accountant/manager, I want to adjust shop balance
- **Acceptance Criteria:**
  - Form: adjustment amount, reason, type (credit/debit)
  - Updates current_balance
  - Creates transaction record
  - Updates customer total_outstanding
- **API:** `POST /api/v1/shops/{id}/adjust-balance`
- **UI:** Balance adjustment modal

---

### 4.5 Customer Mobile App

**CUSTAPP-001: Customer Login**
- **Story:** As customer, I want to login to mobile app
- **Acceptance Criteria:**
  - Enter phone number
  - Receive OTP
  - Login success shows shops list
- **UI:** Login screen

**CUSTAPP-002: Shop Selection (Optimized for Single Shop)**
- **Story:** As customer, I want to select which shop I'm ordering for
- **Acceptance Criteria:**
  - If customer has 1 shop:
    - Skip selection, go directly to shop dashboard
    - Show shop name in header
  - If customer has multiple shops:
    - Show shop list as cards (photo, name, type, balance)
    - Tap to enter shop
    - Can switch shops from menu
- **UI:** Shop dashboard / Shop selector

**CUSTAPP-003: Shop Dashboard**
- **Story:** As customer, I want to see my shop details and place orders
- **Acceptance Criteria:**
  - Shop info: name, address, balance
  - Current order status (if active)
  - "New Order" button (disabled if active order exists)
  - Order history
  - Payments history
  - Shop photos view
- **UI:** Shop dashboard screen

**CUSTAPP-004: Create Order**
- **Story:** As customer, I want to place an order for my shop
- **Acceptance Criteria:**
  - Select products from catalog
  - Set quantities
  - See running total
  - Add notes
  - Submit order
  - Error if shop already has active order
- **API:** `POST /api/v1/orders`
- **UI:** Order creation screen

**CUSTAPP-005: Modify Order**
- **Story:** As customer, I want to modify my order before delivery
- **Acceptance Criteria:**
  - Can modify until status is OUT_FOR_DELIVERY or later
  - Edit quantities, add/remove items, edit notes
  - Track modification history
  - Notify assigned agent
- **API:** `PUT /api/v1/orders/{id}`
- **UI:** Order edit screen

**CUSTAPP-006: View Active Order**
- **Story:** As customer, I want to track my current order
- **Acceptance Criteria:**
  - Show order status timeline
  - Product list with quantities
  - Total amount
  - Expected delivery date
  - Modify button (if modifiable)
- **UI:** Order detail screen

---

### 4.6 Order Management (Staff)

**ORD-001: Create Order for Customer**
- **Story:** As agent, I want to create order on behalf of customer
- **Acceptance Criteria:**
  - Select customer â†’ select shop (if multiple)
  - Add products, quantities
  - Check stock availability
  - Auto-calculate totals
  - Save as draft or confirm
  - Validate: shop must not have active order
- **API:** `POST /api/v1/orders`
- **UI:** Order creation form

**ORD-002: Order List**
- **Story:** As staff, I want to see all orders in my warehouse
- **Acceptance Criteria:**
  - Filter by: status, customer, shop, date range
  - Sort by: date, amount, status
  - Color coding by status
  - Quick actions: view, update status, print
- **API:** `GET /api/v1/orders`
- **UI:** Orders grid

**ORD-003: Order Status Workflow**
- **Story:** As staff, I want to move orders through statuses
- **Acceptance Criteria:**
  - DRAFT â†’ CONFIRMED (agent/manager)
  - CONFIRMED â†’ IN_PRODUCTION (linked to production)
  - IN_PRODUCTION â†’ READY
  - READY â†’ OUT_FOR_DELIVERY
  - OUT_FOR_DELIVERY â†’ DELIVERED
  - Any â†’ CANCELLED (with reason)
  - When DELIVERED: shop.has_active_order = false
- **API:** `PATCH /api/v1/orders/{id}/status`
- **UI:** Status buttons on order detail

**ORD-004: Staff Modify Order**
- **Story:** As agent, I want to modify customer order
- **Acceptance Criteria:**
  - Same rules as customer modification
  - Can modify on behalf of customer
  - Audit trail shows who modified
- **API:** `PUT /api/v1/orders/{id}`
- **UI:** Edit order form

**ORD-005: Order Blocking Validation**
- **Story:** As system, I should prevent multiple active orders per shop
- **Acceptance Criteria:**
  - API validates shop.has_active_order on order creation
  - Clear error message: "Shop already has active order #{order_number}"
  - Suggest: modify existing order or wait for delivery
- **API:** Validation in order creation
- **UI:** Error message handling

---

### 4.7 Inter-Warehouse Transfer

**TRANS-001: Initiate Transfer**
- **Story:** As manager, I want to transfer stock to another warehouse
- **Acceptance Criteria:**
  - Select destination warehouse
  - Add products and quantities
  - Check source stock availability
  - Submit transfer request
  - Status: PENDING_APPROVAL (or auto-approved if same manager)
- **API:** `POST /api/v1/transfers`
- **UI:** Transfer creation form

**TRANS-002: Transfer Approval Workflow**
- **Story:** As destination manager, I want to approve/reject transfers
- **Acceptance Criteria:**
  - Receive notification of pending transfer
  - View transfer details (products, quantities)
  - Approve: status â†’ APPROVED, can proceed with shipment
  - Reject: status â†’ REJECTED, provide reason
  - Auto-approve if same user is manager of both warehouses
- **API:** 
  - `GET /api/v1/transfers/pending`
  - `POST /api/v1/transfers/{id}/approve`
  - `POST /api/v1/transfers/{id}/reject`
- **UI:** Transfer approval modal

**TRANS-003: Complete Transfer**
- **Story:** As manager, I want to complete approved transfer
- **Acceptance Criteria:**
  - Source warehouse: mark as shipped (status â†’ IN_TRANSIT)
  - Destination warehouse: receive and verify quantities
  - Status â†’ COMPLETED
  - Inventory updated in both warehouses
  - Transactions recorded
- **API:** 
  - `POST /api/v1/transfers/{id}/ship`
  - `POST /api/v1/transfers/{id}/receive`
- **UI:** Transfer completion workflow

**TRANS-004: Transfer List**
- **Story:** As manager, I want to see all transfers
- **Acceptance Criteria:**
  - Filter: outgoing, incoming, status, date
  - Shows source/destination warehouses
  - Products and quantities
  - Approval status
- **API:** `GET /api/v1/transfers`
- **UI:** Transfer grid

**TRANS-005: Admin Direct Transfer**
- **Story:** As super admin, I want to transfer without approval
- **Acceptance Criteria:**
  - Create transfer with status = COMPLETED directly
  - No approval workflow
  - Immediate inventory update
- **API:** `POST /api/v1/admin/transfers` (direct endpoint)
- **UI:** Admin transfer form

---

### 4.8 Inventory Management

**INV-001: Product Management**
- **Story:** As manager, I want to manage products per warehouse
- **Acceptance Criteria:**
  - Products isolated per warehouse
  - Same product can exist in multiple warehouses
  - Create, edit, deactivate products
- **API:** `POST /api/v1/products`, `PUT /api/v1/products/{id}`
- **UI:** Product management

**INV-002: Stock View**
- **Story:** As staff, I want to see current stock levels
- **Acceptance Criteria:**
  - Filter by product, location
  - See quantity on hand, reserved, available
  - Low stock alerts per warehouse
- **API:** `GET /api/v1/inventory`
- **UI:** Inventory dashboard

**INV-003: Stock Adjustment**
- **Story:** As manager, I want to adjust stock
- **Acceptance Criteria:**
  - Form: product, location, adjustment quantity, reason
  - Creates transaction record
  - Audit trail
- **API:** `POST /api/v1/inventory/adjustments`
- **UI:** Adjustment form

---

## 5. API Endpoints Summary

### Authentication
```
POST /api/v1/auth/login
POST /api/v1/auth/send-otp
POST /api/v1/auth/verify-otp
POST /api/v1/auth/refresh-token
GET  /api/v1/users/me/warehouses
POST /api/v1/users/switch-warehouse
```

### Warehouses
```
GET    /api/v1/warehouses
POST   /api/v1/warehouses
GET    /api/v1/warehouses/{id}
PUT    /api/v1/warehouses/{id}
DELETE /api/v1/warehouses/{id}
POST   /api/v1/warehouses/{id}/assign-staff
GET    /api/v1/warehouses/{id}/staff
```

### Shop Types
```
GET    /api/v1/shop-types
POST   /api/v1/shop-types
PUT    /api/v1/shop-types/{id}
DELETE /api/v1/shop-types/{id}
```

### Customers & Shops
```
GET    /api/v1/customers
POST   /api/v1/customers
GET    /api/v1/customers/{id}
PUT    /api/v1/customers/{id}
GET    /api/v1/customers/{id}/shops
POST   /api/v1/customers/{id}/shops
GET    /api/v1/shops/{id}
PUT    /api/v1/shops/{id}
POST   /api/v1/shops/{id}/photos
DELETE /api/v1/shops/{id}/photos/{photo_id}
POST   /api/v1/shops/{id}/adjust-balance
```

### Orders
```
GET    /api/v1/orders
POST   /api/v1/orders
GET    /api/v1/orders/{id}
PUT    /api/v1/orders/{id}
PATCH  /api/v1/orders/{id}/status
GET    /api/v1/orders/{id}/history
```

### Inventory
```
GET    /api/v1/inventory
POST   /api/v1/inventory/adjustments
GET    /api/v1/inventory/transactions
GET    /api/v1/products
POST   /api/v1/products
PUT    /api/v1/products/{id}
```

### Transfers
```
GET    /api/v1/transfers
POST   /api/v1/transfers
GET    /api/v1/transfers/{id}
POST   /api/v1/transfers/{id}/approve
POST   /api/v1/transfers/{id}/reject
POST   /api/v1/transfers/{id}/ship
POST   /api/v1/transfers/{id}/receive
GET    /api/v1/transfers/pending
```

### Utilities
```
POST /api/v1/utils/geocode-reverse  # Get address from lat/long
POST /api/v1/utils/upload-image
```

---

## 6. To Discuss Later List

Per your request, here's the list of topics we still need to discuss:

1. âœ… ~~Multi-warehouse architecture~~ (COMPLETED)
2. âœ… ~~Customer-shop hierarchy~~ (COMPLETED)
3. âœ… ~~Inventory transfer workflow~~ (COMPLETED)
4. â³ **Staff roles per warehouse** - What are the specific roles and permissions?
5. â³ Production planning module - Do we need manufacturing features?
6. â³ Invoicing & payments - How does billing work?
7. â³ Reporting requirements - What reports do you need?
8. â³ Notifications - SMS, email, push?
9. â³ Pricing/tier structure - Any subscription or pricing models?

---

## 7. Data Flow Diagrams

### Customer Creation Flow
```
Agent/Staff
    â”‚
    â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚ Enter Customer    â”‚
â”‚ Phone             â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
          â”‚
    â”Œâ”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”
    â–¼           â–¼
Exists?     New Customer
    â”‚
    â–¼
Show Existing  â—„â”€â”€â”€â”€â”€â”€â”€â”
or Continue            â”‚
    â”‚                   â”‚
    â–¼                   â”‚
Enter Shop Details      â”‚
    â”‚                   â”‚
    â–¼                   â”‚
PINPOINT Button         â”‚
    â”‚                   â”‚
    â–¼                   â”‚
Open Map â”€â”€â”€â”€â”€â”€â–º Get Coordinates
    â”‚                   â”‚
    â–¼                   â”‚
Reverse Geocode         â”‚
    â”‚                   â”‚
    â–¼                   â”‚
Auto-fill Address       â”‚
    â”‚                   â”‚
    â–¼                   â”‚
Add GST, Photos,        â”‚
Opening Balance         â”‚
    â”‚                   â”‚
    â–¼                   â”‚
Create Customer         â”‚
    â”‚                   â”‚
    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
              â–¼
    Customer + Shop Created
```

### Order Flow
```
Customer/Agent
    â”‚
    â–¼
Select Customer + Shop
    â”‚
    â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚ Check: has_active_   â”‚
â”‚ order = false?       â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
           â”‚
    â”Œâ”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”
    â–¼             â–¼
   YES            NO
    â”‚              â”‚
    â–¼              â–¼
Create Order    Error: Active
    â”‚           order exists
    â–¼              â”‚
Draft â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
    â”‚
    â–¼
Confirm
    â”‚
    â–¼
In Production
    â”‚
    â–¼
Ready
    â”‚
    â–¼
Out for Delivery
    â”‚
    â–¼
Delivered
    â”‚
    â–¼
has_active_order = false
```

### Inter-Warehouse Transfer Flow
```
Source Manager          System           Destination Manager
     â”‚                      â”‚                      â”‚
     â”‚  Initiate Transfer   â”‚                      â”‚
     â”‚â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â–ºâ”‚                      â”‚
     â”‚                      â”‚                      â”‚
     â”‚                      â”‚  Check: Same manager?â”‚
     â”‚                      â”‚         for both?    â”‚
     â”‚                      â”‚                      â”‚
     â”‚               â”Œâ”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”               â”‚
     â”‚               â–¼             â–¼               â”‚
     â”‚              YES           NO               â”‚
     â”‚               â”‚             â”‚               â”‚
     â”‚               â”‚             â–¼               â”‚
     â”‚               â”‚     PENDING_APPROVAL        â”‚
     â”‚               â”‚            â”‚                â”‚
     â”‚               â”‚            â–¼                â”‚
     â”‚               â”‚    Send Notification â”€â”€â”€â”€â”€â”€â”€â–ºâ”‚
     â”‚               â”‚            â”‚                â”‚
     â”‚     AUTO     â”‚            â”‚    Approve/Reject
     â”‚   APPROVED   â”‚â—„â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¼â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
     â”‚â—„â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜            â”‚                â”‚
     â”‚               â”‚            â”‚                â”‚
     â”‚               â”‚            â”‚                â”‚
     â”‚  Ship         â”‚            â”‚                â”‚
     â”‚  Items        â”‚            â”‚                â”‚
     â”‚â”€â”€â”€â”€â”€â”€â”        â”‚            â”‚                â”‚
     â”‚      â”‚        â”‚            â”‚                â”‚
     â”‚      â–¼        â”‚            â”‚                â”‚
     â”‚  IN_TRANSIT   â”‚            â”‚                â”‚
     â”‚      â”‚        â”‚            â”‚                â”‚
     â”‚      â””â”€â”€â”€â”€â”€â”€â”€â”€â–º            â”‚                â”‚
     â”‚               â”‚            â”‚                â”‚
     â”‚               â”‚            â”‚                â”‚
     â”‚               â”‚â—„â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜   Receive     â”‚
     â”‚               â”‚              Items         â”‚
     â”‚               â”‚â—„â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
     â”‚               â”‚
     â–¼               â–¼
     â”‚        COMPLETED
     â”‚               â”‚
     â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
     Update Inventory
     Both Warehouses
```

---

## 8. Technical Implementation Notes

### 8.1 Multi-Warehouse Query Pattern
```python
# All queries must filter by warehouse_id
# For staff with current_warehouse_id:
def get_orders(db: Session, user: User):
    return db.query(Order).filter(
        Order.warehouse_id == user.current_warehouse_id
    ).all()

# For super admin with specific warehouse:
def get_orders_admin(db: Session, warehouse_id: UUID = None):
    query = db.query(Order)
    if warehouse_id:
        query = query.filter(Order.warehouse_id == warehouse_id)
    return query.all()
```

### 8.2 Shop Active Order Constraint
```python
# Database level constraint or application validation
# Recommended: Application validation with database check

def create_order(db: Session, shop_id: UUID, order_data: dict):
    shop = db.query(Shop).filter(Shop.id == shop_id).first()
    
    if shop.has_active_order:
        active_order = db.query(Order).filter(
            Order.id == shop.active_order_id
        ).first()
        raise HTTPException(
            status_code=400,
            detail=f"Shop already has active order {active_order.order_number}"
        )
    
    # Create order
    order = Order(**order_data)
    db.add(order)
    
    # Update shop
    shop.has_active_order = True
    shop.active_order_id = order.id
    
    db.commit()
    return order
```

### 8.3 Transfer Approval Logic
```python
def initiate_transfer(db: Session, from_wh: UUID, to_wh: UUID, user: User):
    transfer = WarehouseTransfer(
        from_warehouse_id=from_wh,
        to_warehouse_id=to_wh,
        requested_by=user.id,
        status=TransferStatus.PENDING_APPROVAL
    )
    
    # Check if same manager
    from_managers = get_warehouse_managers(db, from_wh)
    to_managers = get_warehouse_managers(db, to_wh)
    
    common_managers = set(from_managers) & set(to_managers)
    
    if user.id in common_managers or user.is_super_admin:
        transfer.status = TransferStatus.APPROVED
        transfer.approved_by = user.id
        transfer.approved_at = datetime.utcnow()
        transfer.auto_approved = True
    
    db.add(transfer)
    db.commit()
    return transfer
```

---

## 9. Inventory & Stock Management (Robust Multi-Level)

### 9.1 Stock Architecture Overview

```
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚                      WAREHOUSE STOCK                             â”‚
â”‚                  (Main Inventory Pool)                         â”‚
â”‚                    Operator/Manager Managed                     â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                  â”‚                       â”‚
                  â”‚ Transfer (Request)    â”‚ Direct Sale
                  â”‚                       â”‚
                  â–¼                       â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚      AGENT STOCK          â”‚    â”‚     POS (Walk-in)        â”‚
â”‚  (Per Agent Inventory)    â”‚    â”‚  (Warehouse Default Shop)â”‚
â”‚  Managed by: Operator      â”‚    â”‚  Auto-created on WH      â”‚
â”‚  + Approval Workflow       â”‚    â”‚  creation                â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
           â”‚                                   â”‚
           â”‚ Sale Recorded                   â”‚ Direct Sale
           â”‚ (Deducts Agent Stock)           â”‚ (Deducts WH Stock)
           â–¼                                   â–¼
    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”                    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
    â”‚    SHOP      â”‚                    â”‚   Walk-in    â”‚
    â”‚   (Customer) â”‚                    â”‚   Customer   â”‚
    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜                    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜

STOCK FLOWS:
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  FLOW 1: Warehouse â†’ Agent (Request/Approve Pattern)         â”‚
â”‚  FLOW 2: Agent â†’ Warehouse Return (Request/Approve/Verify)   â”‚
â”‚  FLOW 3: Agent â†’ Shop (Sale - Auto-deduct Agent Stock)        â”‚
â”‚  FLOW 4: Warehouse â†’ POS (Direct Sale - Deduct WH Stock)      â”‚
â”‚  FLOW 5: Warehouse â†” Agent (Auto-transfer on low stock)       â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

### 9.2 Stock Level Data Models

```python
# Warehouse Stock - Main inventory pool
class WarehouseStock:
    id: UUID (PK)
    warehouse_id: UUID (FK)
    product_id: UUID (FK)
    quantity_on_hand: int      # Total available in warehouse
    quantity_reserved: int     # For pending transfers, orders
    quantity_available: int    # Computed: on_hand - reserved
    location: str               # Bin/Shelf location
    last_counted_at: datetime
    updated_at: datetime

# Agent Stock - Individual agent inventory  
class AgentStock:
    id: UUID (PK)
    agent_id: UUID (FK -> User)      # Agent who holds this stock
    warehouse_id: UUID (FK)           # Which warehouse this belongs to
    product_id: UUID (FK)
    quantity_held: int                # Current stock with agent
    quantity_committed: int           # For pending sales
    quantity_available: int           # Computed: held - committed
    last_updated: datetime
    
    class Meta:
        unique_together = [['agent_id', 'product_id']]

# POS Shop - Auto-created for walk-in sales
class POSShop:
    id: UUID (PK)
    warehouse_id: UUID (FK, unique)   # One POS per warehouse
    shop_code: str (unique)           # "POS-{warehouse_code}"
    name: str                         # "{Warehouse Name} - POS"
    is_active: bool
    opening_balance: Decimal           # Can be set by manager
    current_balance: Decimal
    created_at: datetime
    
    # Linked to warehouse for stock deductions
    linked_warehouse_id: UUID (FK)

# Stock Request - Agent requests stock from warehouse
class StockRequest:
    id: UUID (PK)
    request_number: str (unique, e.g., "SRQ-001-20250414-001")
    
    # Request details
    request_type: Enum[ADD, RETURN]
    warehouse_id: UUID (FK)           # Source warehouse
    agent_id: UUID (FK)               # Requesting agent
    
    # Status workflow
    status: Enum[
        PENDING,           # Awaiting operator approval
        PARTIAL,           # Partially fulfilled (for ADD)
        APPROVED,          # Approved, ready for fulfillment
        REJECTED,          # Rejected with reason
        IN_TRANSIT,        # Stock moving to agent (ADD)
        READY_FOR_PICKUP,  # Return ready for agent to bring
        COMPLETED,         # Fully processed
        CANCELLED
    ]
    
    # Requested by
    requested_by: UUID (FK)
    requested_at: datetime
    request_notes: text
    
    # Approval
    approved_by: UUID (FK, optional)
    approved_at: datetime (optional)
    rejection_reason: text (optional)
    
    # Discrepancy handling (for RETURNS)
    has_discrepancy: bool              # True if count mismatch
    discrepancy_reason: Enum[          # Why discrepancy
        AGENT_HOLDING,     # Still with agent
        DAMAGE,            # Damaged in transit
        THEFT,             # Suspected theft
        ERROR              # Counting error
    ] (optional)
    discrepancy_notes: text (optional)
    
    # Items
    request_lines: List[StockRequestLine]
    
    # Totals
    total_items_requested: int
    total_items_approved: int
    total_items_discrepant: int
    
    created_at: datetime
    updated_at: datetime

class StockRequestLine:
    id: UUID (PK)
    stock_request_id: UUID (FK)
    product_id: UUID (FK)
    
    # Requested quantity
    quantity_requested: int
    
    # Approved quantity (operator can adjust)
    quantity_approved: int (optional)
    
    # For RETURN: actual received quantity
    quantity_received: int (optional)
    
    # Discrepancy quantity (for RETURNS)
    quantity_discrepant: int (optional)  # Difference: expected - received
    
    # Operator notes
    operator_notes: text (optional)
    
    # Status per line
    status: Enum[PENDING, APPROVED, REJECTED, FULFILLED, DISCREPANCY]
    
    created_at: datetime
    updated_at: datetime

# Stock Transaction - Complete audit trail
class StockTransaction:
    id: UUID (PK)
    transaction_number: str (unique)
    
    # What happened
    transaction_type: Enum[
        WAREHOUSE_RECEIPT,      # From supplier
        WAREHOUSE_ADJUSTMENT,   # Stock count correction
        WAREHOUSE_TO_AGENT,     # Transfer to agent
        AGENT_TO_WAREHOUSE,     # Return from agent
        AGENT_SALE,             # Agent sold to shop
        AGENT_ADJUSTMENT,       # Agent stock correction
        POS_SALE,               # Walk-in sale from warehouse
        POS_ADJUSTMENT,         # POS stock correction
        TRANSFER_BETWEEN_WAREHOUSES,  # Inter-warehouse
        AUTO_TRANSFER           # Auto top-up agent stock
    ]
    
    # Stock locations
    from_location_type: Enum[WAREHOUSE, AGENT, POS]
    from_location_id: UUID
    to_location_type: Enum[WAREHOUSE, AGENT, POS, SHOP]
    to_location_id: UUID (optional for sales)
    
    # Product & Quantity
    product_id: UUID (FK)
    quantity: int (positive for receipt, negative for issue)
    
    # References
    reference_type: str (e.g., "ORDER", "STOCK_REQUEST", "ADJUSTMENT")
    reference_id: UUID
    
    # Discrepancy info (for returns)
    is_discrepancy: bool
    expected_quantity: int (optional)
    actual_quantity: int (optional)
    discrepancy_reason: Enum (optional)
    
    # Who
    created_by: UUID (FK -> User)
    created_at: datetime
    
    # Notes
    notes: text
    
    # Warehouse context (for filtering)
    warehouse_id: UUID (FK)
```

### 9.3 Auto-Transfer Configuration

```python
class AgentAutoTransferConfig:
    id: UUID (PK)
    agent_id: UUID (FK)
    product_id: UUID (FK)
    warehouse_id: UUID (FK)
    
    # Thresholds
    min_threshold: int           # When agent stock goes below this
    reorder_quantity: int         # Transfer this much
    
    # Notifications
    notify_operator: bool        # Notify operator on auto-transfer
    notify_manager: bool         # Notify manager as well
    
    is_active: bool
    created_at: datetime
    
    class Meta:
        unique_together = [['agent_id', 'product_id']]
```

### 9.4 Stock Request Workflow

**ADD Request (Warehouse â†’ Agent):**
```
Agent                          Operator/Manager
  â”‚                                  â”‚
  â”‚ 1. Request Stock                â”‚
  â”‚â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â–ºâ”‚
  â”‚                                  â”‚
  â”‚                            2. Review Request
  â”‚                            (See current WH stock)
  â”‚                                  â”‚
  â”‚                            3. Approve/Partial/Reject
  â”‚                            - Can adjust quantities
  â”‚â—„â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”‚
  â”‚                                  â”‚
  â”‚ 4. If Approved:                  â”‚
  â”‚    - Deduct WH stock            â”‚
  â”‚    - Add to Agent stock         â”‚
  â”‚    - Create transaction         â”‚
  â”‚                                  â”‚
  â”‚ 5. Receive Notification        â”‚
  â”‚â—„â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”‚
```

**RETURN Request (Agent â†’ Warehouse):**
```
Agent                          Operator/Manager
  â”‚                                  â”‚
  â”‚ 1. Request Return               â”‚
  â”‚ (Specify items to return)       â”‚
  â”‚â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â–ºâ”‚
  â”‚                                  â”‚
  â”‚                            2. Review Return
  â”‚                            3. Count Physical Stock
  â”‚                                  â”‚
  â”‚                            4. Compare:
  â”‚                               Expected: 50
  â”‚                               Actual: 49
  â”‚                                  â”‚
  â”‚                            5. Enter Actual: 49
  â”‚                               Discrepancy: 1
  â”‚                                  â”‚
  â”‚                            6. Handle Discrepancy:
  â”‚                               Option A: AGENT_HOLDING
  â”‚                                  â†’ Agent stock = 1
  â”‚                               Option B: ERROR
  â”‚                                  â†’ Agent stock = 0
  â”‚                                  â†’ Log discrepancy
  â”‚                                  â–¼
  â”‚                            7. Approve Return
  â”‚â—„â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”‚
  â”‚                                  â”‚
  â”‚ 8. Bring Stock to WH            â”‚
  â”‚                                  â”‚
  â”‚                            9. Receive & Update WH stock
  â”‚                            10. Transaction recorded
```

---

## 10. Feature Requirements - Stock Management

### 10.1 Warehouse Stock View

**INV-001: Stock Dashboard**
- **Story:** As operator/manager, I want to see warehouse stock levels
- **Acceptance Criteria:**
  - Filter by product, category, stock level (low/normal)
  - Show: product, SKU, on_hand, reserved, available
  - Color code: red for below reorder level
  - Quick actions: adjust, transfer to agent
  - Export to CSV
- **API:** `GET /api/v1/inventory/warehouse`
- **UI:** Stock dashboard at `/inventory/warehouse`

**INV-002: Stock Detail View**
- **Story:** As operator, I want to see stock transaction history
- **Acceptance Criteria:**
  - All transactions for product
  - Filter by date, type, user
  - Running balance
  - Export transaction log
- **API:** `GET /api/v1/inventory/warehouse/{product_id}/transactions`
- **UI:** Stock detail modal

**INV-003: Warehouse Stock Adjustment**
- **Story:** As operator, I want to adjust warehouse stock
- **Acceptance Criteria:**
  - Select product
  - Enter actual count
  - System calculates adjustment (+/-)
  - Enter reason
  - Requires manager approval if adjustment > $500
  - Create transaction record
- **API:** `POST /api/v1/inventory/warehouse/adjustments`
- **UI:** Adjustment form

---

### 10.2 Agent Stock Management

**AGENTSTOCK-001: View Agent Stock**
- **Story:** As operator, I want to see stock held by agents
- **Acceptance Criteria:**
  - List all agents with their stock summary
  - Filter by agent, product
  - Show: agent name, product, quantity held
  - Click to see agent's full stock
  - Low stock alerts per agent
- **API:** `GET /api/v1/inventory/agents`
- **UI:** Agent stock grid

**AGENTSTOCK-002: Agent Stock Detail**
- **Story:** As manager, I want to see detailed agent stock
- **Acceptance Criteria:**
  - All products held by agent
  - Current quantity, committed, available
  - Transaction history
  - Active orders using agent stock
  - Pending return requests
- **API:** `GET /api/v1/inventory/agents/{agent_id}`
- **UI:** Agent stock detail page

**AGENTSTOCK-003: Force Adjust Agent Stock**
- **Story:** As manager, I want to correct agent stock
- **Acceptance Criteria:**
  - Similar to warehouse adjustment
  - Enter reason
  - Notification to agent
  - Audit trail
- **API:** `POST /api/v1/inventory/agents/{agent_id}/adjustments`
- **UI:** Adjustment modal

---

### 10.3 Stock Requests (Agent â†” Warehouse)

**STOCKREQ-001: Agent Request Stock (ADD)**
- **Story:** As agent, I want to request stock from warehouse
- **Acceptance Criteria:**
  - Mobile-friendly interface
  - Select products, enter quantities
  - See current warehouse stock (if permission enabled)
  - See own current stock
  - Add notes
  - Submit request
  - Status: PENDING
- **API:** `POST /api/v1/stock-requests` (type=ADD)
- **UI:** Request form (mobile app + web)

**STOCKREQ-002: Agent Request Return**
- **Story:** As agent, I want to return stock to warehouse
- **Acceptance Criteria:**
  - Select from current agent stock
  - Enter quantities to return
  - Submit request
  - Status: PENDING
  - Cannot return more than held
- **API:** `POST /api/v1/stock-requests` (type=RETURN)
- **UI:** Return request form

**STOCKREQ-003: View Stock Requests**
- **Story:** As agent/operator, I want to see all requests
- **Acceptance Criteria:**
  - Agent: see own requests
  - Operator: see all requests for warehouse
  - Filter by: type (ADD/RETURN), status, date
  - Sort by: date, status
- **API:** `GET /api/v1/stock-requests`
- **UI:** Request list

**STOCKREQ-004: Operator Approve ADD Request**
- **Story:** As operator, I want to approve stock requests
- **Acceptance Criteria:**
  - View request details
  - See current warehouse stock levels
  - Approve full quantity OR partial quantity
  - Reject with reason
  - If approved:
    - Deduct from warehouse stock
    - Add to agent stock
    - Create transaction
    - Notify agent
- **API:** 
  - `POST /api/v1/stock-requests/{id}/approve`
  - `POST /api/v1/stock-requests/{id}/reject`
- **UI:** Approval modal with quantity adjustment

**STOCKREQ-005: Operator Process RETURN Request (Robust Discrepancy Handling)**
- **Story:** As operator, I want to process agent returns with discrepancy handling
- **Acceptance Criteria:**
  - View return request (expected quantities)
  - Physical count entry form
  - For each product:
    - Enter actual received quantity
    - System calculates discrepancy: expected - actual
    - If discrepancy > 0:
      - Show discrepancy handling options:
        - **AGENT_HOLDING**: Difference stays with agent
        - **ERROR**: Log discrepancy, agent stock becomes 0
        - **DAMAGE**: Mark as damaged, adjust inventory
        - **THEFT**: Log as suspected theft, adjust inventory
      - Enter notes
  - Review summary before finalizing
  - Approve: Update warehouse stock (+actual), update agent stock
  - Create transactions for both stock movements
  - Generate discrepancy report if applicable
  - Notify agent of completion
- **API:** `POST /api/v1/stock-requests/{id}/process-return`
- **UI:** Multi-step return processing wizard
  - Step 1: Physical count entry
  - Step 2: Discrepancy handling (if any)
  - Step 3: Review & confirm
  - Step 4: Complete & receipt

**STOCKREQ-006: Cancel Request**
- **Story:** As agent, I want to cancel pending requests
- **Acceptance Criteria:**
  - Can cancel if status is PENDING
  - Add cancellation reason
  - Update status to CANCELLED
- **API:** `POST /api/v1/stock-requests/{id}/cancel`
- **UI:** Cancel button on request detail

---

### 10.4 Sales & Stock Deduction Flow

**SALESTOCK-001: Agent Records Sale**
- **Story:** As agent, I want to record sale for shop
- **Acceptance Criteria:**
  - Select shop (must be assigned to agent)
  - Add products from agent stock
  - Check stock availability
  - Record quantities
  - Submit order
  - **Deduct from agent stock**
  - Create transaction: AGENT_SALE
  - Update shop balance
  - If agent stock low: notify operator (if auto-transfer configured)
- **API:** `POST /api/v1/orders` (by agent)
- **UI:** Mobile order form

**SALESTOCK-002: Auto-Transfer on Low Stock**
- **Story:** As system, I want to auto-transfer when agent stock is low
- **Acceptance Criteria:**
  - Check agent stock after each sale
  - If below min_threshold:
    - Initiate auto-transfer request
    - Status: AUTO_PENDING
    - Notify operator/manager (per config)
    - Operator can approve/reject
    - If approved: execute transfer
  - Configurable per agent-product pair
- **API:** Background job + `POST /api/v1/stock-requests/auto` (internal)
- **UI:** Notification to operator

**SALESTOCK-003: POS Walk-in Sale**
- **Story:** As operator/manager, I want to record walk-in sales
- **Acceptance Criteria:**
  - Select POS shop (auto-created per warehouse)
  - Add products from warehouse stock
  - Record quantities
  - **Deduct from warehouse stock**
  - Create transaction: POS_SALE
  - Update POS shop balance
  - Cash/credit payment handling
- **API:** `POST /api/v1/pos/sales`
- **UI:** POS sale form

**SALESTOCK-004: Handle Insufficient Agent Stock**
- **Story:** As agent, I want to record sale even without stock
- **Acceptance Criteria:**
  - If agent has 0 stock:
    - Show warning: "No stock available"
    - Option A: Request stock first (goto stock request)
    - Option B: Sell from warehouse directly
      - If selected: Create order with warehouse_stock_source flag
      - Deduct from warehouse stock (not agent)
      - Mark as "WAREHOUSE_DIRECT" sale
      - Add to agent's delivery list but stock from WH
    - Option C: Record as PRE-ORDER
      - Order created, status: PENDING_STOCK
      - Agent gets notified when stock available
- **API:** `POST /api/v1/orders` (with stock_source param)
- **UI:** Stock source selection modal

---

### 10.5 POS Shop Management

**POS-001: Auto-Create POS on Warehouse Creation**
- **Story:** As system, auto-create POS when warehouse created
- **Acceptance Criteria:**
  - Trigger: After warehouse creation
  - Create Shop record:
    - shop_code: "POS-{warehouse_code}"
    - name: "{warehouse_name} - POS"
    - shop_type: "POS" (predefined type)
    - is_walkin: True
    - warehouse_id: {warehouse_id}
  - Link to warehouse
  - Default opening_balance: 0
  - Visible only to warehouse staff
- **API:** Auto-triggered in warehouse creation service
- **UI:** N/A (backend)

**POS-002: Configure POS Settings**
- **Story:** As manager, I want to configure POS settings
- **Acceptance Criteria:**
  - Set opening balance
  - Enable/disable POS
  - Set default customer (walk-in)
  - Configure payment methods
- **API:** `PUT /api/v1/pos/{warehouse_id}/settings`
- **UI:** POS settings page

**POS-003: View POS Transactions**
- **Story:** As manager, I want to see POS sales
- **Acceptance Criteria:**
  - All walk-in sales
  - Daily summary
  - Cash reconciliation
  - Outstanding payments
- **API:** `GET /api/v1/pos/transactions`
- **UI:** POS report page

---

### 10.6 Stock Reports & Audit

**STOCKRPT-001: Daily Stock Reconciliation**
- **Story:** As manager, I want daily stock summary
- **Acceptance Criteria:**
  - Opening balance per location
  - All inflows (receipts, transfers in)
  - All outflows (sales, transfers out)
  - Closing balance
  - Discrepancies highlighted
- **API:** `GET /api/v1/reports/stock/daily`
- **UI:** Daily reconciliation report

**STOCKRPT-002: Agent Stock Report**
- **Story:** As manager, I want agent stock status
- **Acceptance Criteria:**
  - Per agent: products, quantities, values
  - Days since last stock request
  - Overdue returns
  - Low stock alerts
- **API:** `GET /api/v1/reports/stock/agents`
- **UI:** Agent stock report

**STOCKRPT-003: Stock Transaction Log**
- **Story:** As admin, I want complete audit trail
- **Acceptance Criteria:**
  - All transactions across all locations
  - Filter: warehouse, location type, date, product
  - Search by transaction number
  - Export to Excel
  - Drill down to details
- **API:** `GET /api/v1/reports/stock/transactions`
- **UI:** Transaction audit report

---

## 11. Permission-Based Feature Access (Granular Control)

### 11.1 Permission System

```python
class UserPermission:
    id: UUID (PK)
    user_id: UUID (FK)
    permission_code: str  # e.g., "inventory.view_warehouse"
    is_enabled: bool       # True = has permission, False = denied
    granted_by: UUID (FK -> Admin)
    granted_at: datetime
    
    # Context
    warehouse_id: UUID (FK, optional)  # Permission specific to warehouse
    
# Available Permissions (Granular)
PERMISSIONS = {
    # Inventory Permissions
    "inventory.view_warehouse": "View warehouse stock",
    "inventory.view_agent_stock": "View stock held by agents",
    "inventory.view_own_stock": "View only own agent stock",
    "inventory.adjust_warehouse": "Adjust warehouse stock",
    "inventory.adjust_agent_stock": "Adjust agent stock (manager only)",
    "inventory.view_all_warehouses": "Super admin: view all WH stocks",
    
    # Stock Request Permissions
    "stock_request.create_add": "Request stock from warehouse",
    "stock_request.create_return": "Request return to warehouse",
    "stock_request.approve_add": "Approve stock add requests",
    "stock_request.process_return": "Process return requests",
    "stock_request.view_own": "View own requests",
    "stock_request.view_all": "View all requests (operator+)",
    
    # Order Permissions
    "order.create": "Create orders",
    "order.create_warehouse_direct": "Create order using warehouse stock",
    "order.view_own": "View own orders (agent)",
    "order.view_all": "View all orders",
    "order.modify": "Modify orders",
    "order.update_status": "Update order status",
    
    # Customer Permissions
    "customer.create": "Create customers",
    "customer.view_own": "View own customers (agent)",
    "customer.view_all": "View all customers",
    "customer.edit": "Edit customer details",
    
    # Shop Permissions
    "shop.create": "Create shops",
    "shop.view_own": "View shops of assigned customers",
    "shop.view_all": "View all shops",
    "shop.edit": "Edit shop details",
    
    # POS Permissions
    "pos.sale": "Record POS sales",
    "pos.view_transactions": "View POS transactions",
    "pos.adjust": "Adjust POS balances",
    
    # Report Permissions
    "reports.view_own": "View own reports",
    "reports.view_warehouse": "View warehouse reports",
    "reports.view_all": "View all reports (super admin)",
    
    # Admin Permissions
    "admin.manage_users": "Manage users",
    "admin.manage_permissions": "Grant/revoke permissions",
    "admin.manage_warehouses": "Create/edit warehouses",
    "admin.transfer_anything": "Transfer between warehouses",
}
```

### 11.2 Permission Management UI

**PERM-001: Admin Permission Editor**
- **Story:** As admin, I want to configure user permissions
- **Acceptance Criteria:**
  - Navigate to user profile
  - "Permissions" tab
  - Grouped by category (Inventory, Orders, etc.)
  - Toggle switches for each permission
  - Context selector: Global or Specific Warehouse
  - Save changes
  - Audit log of permission changes
- **API:** 
  - `GET /api/v1/users/{id}/permissions`
  - `PUT /api/v1/users/{id}/permissions`
- **UI:** Permission management page

**PERM-002: Role-Based Permission Templates**
- **Story:** As admin, I want role-based permission presets
- **Acceptance Criteria:**
  - Predefined roles with permissions:
    - **Agent**: order.create, stock_request.create_add, customer.view_own, etc.
    - **Operator**: inventory.view_warehouse, stock_request.approve_add, etc.
    - **Manager**: All agent + operator + reports + approvals
    - **Marketer**: customer.create, order.create, etc.
  - Apply template to user
  - Can customize after applying
- **API:** `POST /api/v1/users/{id}/apply-role-template`
- **UI:** Role template dropdown + apply button

**PERM-003: Permission Inheritance**
- **Story:** As system, permissions work hierarchically
- **Acceptance Criteria:**
  - Super Admin: All permissions automatically
  - Warehouse Manager: All permissions for assigned warehouse
  - Agent: Limited permissions, can be expanded by admin
  - Default: Least privilege, admin must explicitly grant

---

## 12. Updated API Endpoints

### Stock Management
```
# Warehouse Stock
GET    /api/v1/inventory/warehouse
GET    /api/v1/inventory/warehouse/{product_id}
POST   /api/v1/inventory/warehouse/adjustments
GET    /api/v1/inventory/warehouse/{product_id}/transactions

# Agent Stock
GET    /api/v1/inventory/agents
GET    /api/v1/inventory/agents/{agent_id}
POST   /api/v1/inventory/agents/{agent_id}/adjustments

# Stock Requests
GET    /api/v1/stock-requests
POST   /api/v1/stock-requests
GET    /api/v1/stock-requests/{id}
POST   /api/v1/stock-requests/{id}/approve
POST   /api/v1/stock-requests/{id}/reject
POST   /api/v1/stock-requests/{id}/process-return
POST   /api/v1/stock-requests/{id}/cancel
GET    /api/v1/stock-requests/pending

# POS
GET    /api/v1/pos/{warehouse_id}
POST   /api/v1/pos/sales
GET    /api/v1/pos/transactions
PUT    /api/v1/pos/{warehouse_id}/settings

# Permissions
GET    /api/v1/users/{id}/permissions
PUT    /api/v1/users/{id}/permissions
POST   /api/v1/users/{id}/apply-role-template
```

---

## 13. Success Criteria (Updated)

| Metric | Target |
|--------|--------|
| Customer onboarding time | < 3 minutes |
| Order creation time | < 2 minutes |
| Transfer approval time | < 1 hour (or immediate if auto-approved) |
| Customer app load time | < 2 seconds |
| Multi-warehouse switching | < 1 second |
| Shop geolocation accuracy | < 50 meters |
| System uptime | > 99.5% |
| Active order enforcement | 100% accuracy |
| Stock discrepancy detection | 100% |
| End-of-day stock reconciliation | < 5 minutes |
| Return processing with discrepancy | < 2 minutes |
| Auto-transfer notification latency | < 30 seconds |

---

## 15. Raw Materials & Vendor Management (Purchasing)

### 15.1 Recommendation: Unified Product Model with Types

**Decision**: Use **single Product table** with `type` field rather than separate tables:

```python
class Product:
    id: UUID (PK)
    warehouse_id: UUID (FK)
    
    # Classification
    type: Enum[RAW_MATERIAL, FINISHED_GOOD, PACKAGING, OTHER]
    # RAW_MATERIAL = Items purchased from vendors
    # FINISHED_GOOD = Items sold to customers
    # PACKAGING = Boxes, labels, etc.
    
    # Common fields for all types
    sku: str
    name: str
    description: text
    category: str
    unit_of_measure: str
    
    # Raw Material specific
    is_purchasable: bool           # Can be purchased from vendors
    preferred_vendor_id: UUID (FK, optional)  # Default vendor
    
    # Finished Good specific  
    is_sellable: bool              # Can be sold to customers
    selling_price: Decimal
    
    # Stock management
    reorder_level: int
    reorder_quantity: int
    standard_cost: Decimal         # For valuation
    
    is_active: bool
    created_at: datetime
```

**Benefits of unified model:**
- âœ… Single inventory system
- âœ… Raw materials can become finished goods (if you do manufacturing later)
- âœ… Simpler stock tracking
- âœ… One stock transaction table handles all movements

---

### 15.2 Vendor Management

```python
class Vendor:
    id: UUID (PK)
    warehouse_id: UUID (FK)        # Vendor belongs to warehouse
    
    # Identification
    vendor_code: str (unique per warehouse, e.g., "V001")
    company_name: str
    contact_name: str
    
    # Contact
    phone: str
    email: str
    
    # Address
    address_line1: str
    address_line2: str
    city: str
    state: str
    postal_code: str
    country: str
    
    # Business Details
    gst_number: str (optional)
    tax_id: str (optional)
    payment_terms: int              # Days (e.g., 30 = Net 30)
    
    # Financial tracking
    total_due: Decimal               # Current payable amount
    total_paid: Decimal              # Lifetime payments
    
    # Status
    is_active: bool
    is_verified: bool               # Admin verification
    
    # Metadata
    created_by: UUID (FK)
    created_at: datetime
    updated_at: datetime
    
    # Relationships
    supplied_products: List[VendorProduct]  # Products they supply

class VendorProduct:
    """Link vendor to products they supply with pricing"""
    id: UUID (PK)
    vendor_id: UUID (FK)
    product_id: UUID (FK)           # Must be RAW_MATERIAL type
    
    # Vendor-specific pricing
    unit_price: Decimal              # Price per unit
    min_order_quantity: int          # MOQ
    lead_time_days: int              # Delivery time
    
    # History
    last_purchase_price: Decimal (optional)
    last_purchase_date: datetime (optional)
    
    is_preferred: bool               # Is this the preferred vendor for product?
    is_active: bool
    
    created_at: datetime
```

---

### 15.3 Purchase Order System (3-Step Process)

**Recommended Approach: Purchase Order â†’ Receipt â†’ Payment (Separate)**

```
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚              PURCHASE WORKFLOW                               â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜

Step 1: CREATE PURCHASE ORDER
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”     â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”     â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚   Vendor    â”‚â”€â”€â”€â”€â–ºâ”‚   Select    â”‚â”€â”€â”€â”€â–ºâ”‚   Submit    â”‚
â”‚  Selected   â”‚     â”‚   Products  â”‚     â”‚    PO       â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜     â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜     â””â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”˜
                                                 â”‚
                                                 â–¼
                                          â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
                                          â”‚    PO       â”‚
                                          â”‚   Status:   â”‚
                                          â”‚   PENDING   â”‚
                                          â””â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”˜
                                                 â”‚
Step 2: GOODS RECEIPT                           â”‚
                                                 â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”     â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”     â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚   Receive   â”‚â”€â”€â”€â”€â–ºâ”‚   Verify    â”‚â”€â”€â”€â”€â–ºâ”‚   Update    â”‚
â”‚    Goods    â”‚     â”‚  Quantities â”‚     â”‚    Stock    â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜     â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜     â””â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”˜
                                                 â”‚
                                                 â–¼
                                          â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
                                         â”‚   PO Status:â”‚
                                          â”‚  RECEIVED   â”‚
                                          â”‚Vendor Due â†‘ â”‚
                                          â””â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”˜
                                                 â”‚
Step 3: PAYMENT (Can be immediate or later)     â”‚
                                                 â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”     â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”     â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚   Record    â”‚â”€â”€â”€â”€â–ºâ”‚   Deduct    â”‚â”€â”€â”€â”€â–ºâ”‚   Update    â”‚
â”‚   Payment   â”‚     â”‚  from Due   â”‚     â”‚   Vendor    â”‚
â”‚  (Any time) â”‚     â”‚             â”‚     â”‚   Balance   â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜     â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜     â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

**Why separate Purchase and Payment?**
- âœ… Handle partial payments (pay 50% now, 50% later)
- âœ… Multiple payments per purchase
- âœ… Track vendor payables accurately
- âœ… Better cash flow management
- âœ… Support credit terms (pay after 30 days)

---

### 15.4 Purchase Order Data Models

```python
class PurchaseOrder:
    id: UUID (PK)
    po_number: str (unique, e.g., "PO-001-20250414-001")
    warehouse_id: UUID (FK)
    
    # Vendor
    vendor_id: UUID (FK)
    
    # Status workflow
    status: Enum[
        DRAFT,              # Created, not sent
        SENT,               # Sent to vendor
        ACKNOWLEDGED,       # Vendor confirmed
        PARTIALLY_RECEIVED, # Some items received
        RECEIVED,           # All received
        CANCELLED
    ]
    
    # Dates
    order_date: datetime
    expected_delivery: date
    actual_delivery: datetime (optional)
    
    # Financial
    subtotal: Decimal
    tax_amount: Decimal
    discount_amount: Decimal
    shipping_cost: Decimal
    total_amount: Decimal
    
    # Payment tracking
    amount_paid: Decimal           # Track payments separately
    amount_due: Decimal            # Computed: total - paid
    payment_status: Enum[
        UNPAID,
        PARTIALLY_PAID,
        PAID
    ]
    
    # Notes
    notes: text
    terms_conditions: text
    
    # Users
    created_by: UUID (FK)
    created_at: datetime
    updated_at: datetime
    
    # Lines
    lines: List[PurchaseOrderLine]

class PurchaseOrderLine:
    id: UUID (PK)
    purchase_order_id: UUID (FK)
    product_id: UUID (FK)          # Must be RAW_MATERIAL
    
    # Quantities
    quantity_ordered: int
    quantity_received: int         # Track partial receipts
    quantity_pending: int          # Computed: ordered - received
    
    # Pricing
    unit_price: Decimal            # From VendorProduct or manual
    line_total: Decimal            # quantity_ordered * unit_price
    
    # Receipt tracking
    received_at: datetime (optional)
    received_by: UUID (FK, optional)
    
    # Status
    status: Enum[PENDING, PARTIAL, RECEIVED]
    
    created_at: datetime

class VendorPayment:
    """Separate payment tracking for flexibility"""
    id: UUID (PK)
    payment_number: str (unique)
    warehouse_id: UUID (FK)
    vendor_id: UUID (FK)
    
    # Can link to one or multiple POs
    purchase_order_id: UUID (FK, optional)  # If paying specific PO
    
    # Payment details
    amount: Decimal
    payment_method: Enum[CASH, CHECK, BANK_TRANSFER, UPI, OTHER]
    reference_number: str         # Cheque number, UTR, etc.
    payment_date: date
    
    # For partial payments
    is_partial_payment: bool
    remaining_due: Decimal (optional)
    
    # Against which POs (for bulk payments)
    applied_to_pos: List[VendorPaymentAllocation]
    
    notes: text
    
    # Who recorded
    recorded_by: UUID (FK)
    created_at: datetime

class VendorPaymentAllocation:
    """Track which POs a payment applies to"""
    id: UUID (PK)
    vendor_payment_id: UUID (FK)
    purchase_order_id: UUID (FK)
    amount_applied: Decimal
    created_at: datetime
```

---

### 15.5 Purchase Workflow Features

**PURCHASE-001: Create Purchase Order**
- **Story:** As operator, I want to purchase raw materials from vendor
- **Acceptance Criteria:**
  - Select vendor (filtered by warehouse)
  - Add products (only RAW_MATERIAL type)
  - Auto-populate price from VendorProduct
  - Allow manual price override
  - Auto-calculate totals + tax
  - Set expected delivery date
  - Submit PO (status: DRAFT)
  - Can save as draft or send immediately
- **API:** `POST /api/v1/purchase-orders`
- **UI:** Purchase order form

**PURCHASE-002: Purchase Order List**
- **Story:** As operator, I want to track all purchase orders
- **Acceptance Criteria:**
  - Filter by: vendor, status, date, payment_status
  - Show: PO number, vendor, total, status, payment status
  - Overdue highlighting (past expected delivery)
  - Quick actions: view, receive, record payment
  - Export to CSV
- **API:** `GET /api/v1/purchase-orders`
- **UI:** Purchase orders grid

**PURCHASE-003: Goods Receipt**
- **Story:** As operator, I want to receive goods from vendor
- **Acceptance Criteria:**
  - Find PO by number or vendor
  - Enter quantities received (can be partial)
  - Compare: ordered vs received
  - Update PO line status
  - **If fully received:**
    - Update PO status to RECEIVED
    - Increase raw material stock in warehouse
    - Create stock transaction: WAREHOUSE_RECEIPT
    - **Increase vendor.total_due by PO total**
  - Handle partial receipts (status: PARTIALLY_RECEIVED)
  - Allow rejection of damaged items
- **API:** `POST /api/v1/purchase-orders/{id}/receive`
- **UI:** Goods receipt form

**PURCHASE-004: Record Vendor Payment**
- **Story:** As accountant, I want to pay vendors
- **Acceptance Criteria:**
  - Select vendor (see total_due)
  - Option A: Pay specific PO
  - Option B: Bulk payment (enter amount, auto-allocate to oldest POs)
  - Enter amount, method, reference number
  - Allow partial payments
  - Update vendor.total_due
  - Update PO.amount_paid and payment_status
  - Create VendorPayment record
  - Generate payment receipt
- **API:** `POST /api/v1/vendor-payments`
- **UI:** Payment recording form

**PURCHASE-005: View Vendor Payables**
- **Story:** As manager, I want to see outstanding payables
- **Acceptance Criteria:**
  - List all vendors with due amounts
  - Filter: overdue (past payment terms), high due amount
  - Aging report: 0-30 days, 31-60 days, 60+ days
  - Drill down to POs per vendor
  - Total payable summary
  - Export to Excel
- **API:** `GET /api/v1/vendors/payables`
- **UI:** Vendor payables report

**PURCHASE-006: Vendor Payment History**
- **Story:** As accountant, I want to see payment history
- **Acceptance Criteria:**
  - All payments to vendor
  - Filter by date range, amount
  - Link to POs
  - Export for reconciliation
- **API:** `GET /api/v1/vendors/{id}/payments`
- **UI:** Payment history page

---

### 15.6 Vendor Management Features

**VENDOR-001: Create Vendor**
- **Story:** As operator, I want to add new vendors
- **Acceptance Criteria:**
  - Form: company name, contact, phone, email, address
  - GST/Tax ID
  - Payment terms (days)
  - Auto-generate vendor code
  - Mark as active
- **API:** `POST /api/v1/vendors`
- **UI:** Vendor creation form

**VENDOR-002: Vendor List**
- **Story:** As operator, I want to see all vendors
- **Acceptance Criteria:**
  - Filter by: status, due amount
  - Sort by: name, total due
  - Quick view: total due, last purchase
  - Actions: view, edit, deactivate
- **API:** `GET /api/v1/vendors`
- **UI:** Vendor grid

**VENDOR-003: Link Products to Vendor**
- **Story:** As operator, I want to link raw materials to vendors
- **Acceptance Criteria:**
  - Select vendor
  - Add products they supply
  - Set price per unit, MOQ, lead time
  - Mark as preferred vendor for product
  - Update VendorProduct table
- **API:** `POST /api/v1/vendors/{id}/products`
- **UI:** Vendor-product linking modal

**VENDOR-004: Vendor Detail**
- **Story:** As manager, I want to see vendor full details
- **Acceptance Criteria:**
  - Vendor info, contact, address
  - Products supplied with prices
  - Purchase history
  - Payment history
  - Current due amount
  - Credit status (good/overdue)
- **API:** `GET /api/v1/vendors/{id}`
- **UI:** Vendor detail page

---

### 15.7 Raw Material Stock Flow

```
Vendor Payment Flow:
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚                    INITIAL STATE                            â”‚
â”‚  Vendor.total_due = 0                                      â”‚
â”‚  RawMaterial Stock = 0                                     â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                            â”‚
                            â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  Step 1: Create PO                                        â”‚
â”‚  - Order 100 units @ â‚¹50 = â‚¹5,000                          â”‚
â”‚  - Vendor.total_due = 0 (no change yet)                   â”‚
â”‚  - Stock = 0 (no change yet)                               â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                            â”‚
                            â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  Step 2: Receive Goods                                    â”‚
â”‚  - Receive 100 units                                       â”‚
â”‚  - Stock = 100 (+100)                                      â”‚
â”‚  - Vendor.total_due = â‚¹5,000 (increases)                  â”‚
â”‚  - Create payable                                          â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                            â”‚
                            â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  Step 3: Record Payment (Day 0, 15, 30, etc.)             â”‚
â”‚  - Pay â‚¹3,000                                              â”‚
â”‚  - Vendor.total_due = â‚¹2,000 (â‚¹5,000 - â‚¹3,000)          â”‚
â”‚  - PO.payment_status = PARTIALLY_PAID                      â”‚
â”‚                                                            â”‚
â”‚  Later: Pay â‚¹2,000                                         â”‚
â”‚  - Vendor.total_due = â‚¹0                                   â”‚
â”‚  - PO.payment_status = PAID                                â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

---

### 15.8 API Endpoints (Additional)

```
# Vendors
GET    /api/v1/vendors
POST   /api/v1/vendors
GET    /api/v1/vendors/{id}
PUT    /api/v1/vendors/{id}
DELETE /api/v1/vendors/{id}
GET    /api/v1/vendors/{id}/products
POST   /api/v1/vendors/{id}/products
GET    /api/v1/vendors/payables
GET    /api/v1/vendors/{id}/payments

# Purchase Orders
GET    /api/v1/purchase-orders
POST   /api/v1/purchase-orders
GET    /api/v1/purchase-orders/{id}
PUT    /api/v1/purchase-orders/{id}
POST   /api/v1/purchase-orders/{id}/receive
POST   /api/v1/purchase-orders/{id}/send
POST   /api/v1/purchase-orders/{id}/cancel

# Vendor Payments
GET    /api/v1/vendor-payments
POST   /api/v1/vendor-payments
GET    /api/v1/vendor-payments/{id}
```

---

## 16. Complete Admin Pages Reference

### Pages by Module:

#### **Authentication & Access**
| Page | URL | Description |
|------|-----|-------------|
| Login | `/login` | Staff login |
| Warehouse Selector | `/select-warehouse` | Multi-warehouse users |
| Profile | `/profile` | User settings |
| Permissions | `/profile/permissions` | Permission management |

#### **Super Admin**
| Page | URL | Description |
|------|-----|-------------|
| Dashboard | `/admin/dashboard` | All warehouses summary |
| Warehouses List | `/admin/warehouses` | Manage warehouses |
| Create Warehouse | `/admin/warehouses/new` | Add warehouse |
| Warehouse Detail | `/admin/warehouses/{id}` | View warehouse |
| Users List | `/admin/users` | All users |
| User Permissions | `/admin/users/{id}/permissions` | Grant permissions |
| Inter-Warehouse Transfer | `/admin/transfers` | Transfer anything |
| Shop Types | `/admin/shop-types` | Configure shop types |
| Global Reports | `/admin/reports` | Cross-warehouse reports |

#### **Warehouse Management (Per Warehouse)**
| Page | URL | Description |
|------|-----|-------------|
| Dashboard | `/dashboard` | KPIs, alerts |
| Staff Assignment | `/warehouse/staff` | Assign users |
| Warehouse Settings | `/warehouse/settings` | Config |

#### **Inventory & Stock**
| Page | URL | Description |
|------|-----|-------------|
| Products | `/inventory/products` | All products (raw + finished) |
| Add Product | `/inventory/products/new` | Create product |
| Product Detail | `/inventory/products/{id}` | View/edit product |
| Warehouse Stock | `/inventory/warehouse` | Current stock levels |
| Agent Stock | `/inventory/agents` | Stock held by agents |
| Agent Stock Detail | `/inventory/agents/{id}` | Per agent view |
| Stock Requests | `/inventory/stock-requests` | Add/Return requests |
| Stock Transactions | `/inventory/transactions` | Audit log |
| Adjustments | `/inventory/adjustments` | Stock corrections |

#### **Vendors & Purchasing**
| Page | URL | Description |
|------|-----|-------------|
| Vendors | `/vendors` | Vendor list |
| Add Vendor | `/vendors/new` | Create vendor |
| Vendor Detail | `/vendors/{id}` | View vendor |
| Link Products | `/vendors/{id}/products` | Link materials |
| Purchase Orders | `/purchases/orders` | PO list |
| Create PO | `/purchases/orders/new` | New purchase |
| PO Detail | `/purchases/orders/{id}` | View PO |
| Goods Receipt | `/purchases/orders/{id}/receive` | Receive items |
| Vendor Payables | `/purchases/payables` | Outstanding dues |
| Vendor Payments | `/purchases/payments` | Payment history |
| Record Payment | `/purchases/payments/new` | Pay vendor |

#### **Customers & Shops**
| Page | URL | Description |
|------|-----|-------------|
| Customers | `/customers` | Customer list |
| Add Customer | `/customers/new` | Create customer + shop |
| Customer Detail | `/customers/{id}` | View customer |
| Add Shop | `/customers/{id}/shops/new` | Add shop to customer |
| Edit Shop | `/shops/{id}/edit` | Modify shop |
| Shop Detail | `/shops/{id}` | View shop |
| Adjust Balance | `/shops/{id}/adjust-balance` | Credit/outstanding |

#### **Orders**
| Page | URL | Description |
|------|-----|-------------|
| Orders | `/orders` | All orders |
| Create Order | `/orders/new` | New order |
| Order Detail | `/orders/{id}` | View order |
| Update Status | `/orders/{id}/status` | Change status |
| Modify Order | `/orders/{id}/edit` | Edit items |

#### **POS (Walk-in Sales)**
| Page | URL | Description |
|------|-----|-------------|
| POS Dashboard | `/pos` | Today's sales |
| New Sale | `/pos/new` | Record walk-in sale |
| POS Transactions | `/pos/transactions` | History |
| POS Settings | `/pos/settings` | Configure POS |
| Cash Reconciliation | `/pos/reconciliation` | EOD cash count |

#### **Reports**
| Page | URL | Description |
|------|-----|-------------|
| Inventory Reports | `/reports/inventory` | Stock levels, valuation |
| Stock Reconciliation | `/reports/stock/daily` | Daily EOD report |
| Agent Stock Report | `/reports/stock/agents` | Per agent |
| Sales Report | `/reports/sales` | Revenue, trends |
| Customer Report | `/reports/customers` | Outstanding, activity |
| Vendor Report | `/reports/vendors` | Purchases, payables |
| Transaction Log | `/reports/transactions` | Complete audit |

#### **Settings**
| Page | URL | Description |
|------|-----|-------------|
| Company Settings | `/settings/company` | Business info |
| Payment Methods | `/settings/payment-methods` | Configure |
| Notifications | `/settings/notifications` | SMS/email config |
| Backup & Export | `/settings/backup` | Data export |

---

## 17. Updated To Discuss Later List

1. âœ… ~~Multi-warehouse architecture~~ (COMPLETED)
2. âœ… ~~Customer-shop hierarchy~~ (COMPLETED)
3. âœ… ~~Inventory transfer workflow~~ (COMPLETED)
4. âœ… ~~Multi-level stock (Warehouse â†’ Agent â†’ Shop)~~ (COMPLETED)
5. âœ… ~~Discrepancy handling in returns~~ (COMPLETED)
6. âœ… ~~POS auto-creation~~ (COMPLETED)
7. âœ… ~~Granular permission system~~ (COMPLETED)
8. âœ… ~~Raw Materials & Vendors~~ (COMPLETED)
9. âœ… ~~Purchase Order workflow~~ (COMPLETED)
10. âœ… ~~Vendor Payment tracking~~ (COMPLETED)
11. âœ… ~~Complete Admin Pages~~ (COMPLETED)
12. â³ **Production planning module** - Do you manufacture or just distribute?
13. â³ **Invoicing & payments from customers** - How do customers pay?
14. â³ **Advanced reporting** - Any specific reports?
15. â³ **Notifications** - SMS, email, push preferences?
16. â³ **Delivery route optimization** - Agent route planning?
17. â³ **Offline capability** - Agent app works offline?

---

**END OF PRD - VERSION 2.2**

This PRD now includes complete Raw Materials & Vendor management with:
- âœ… Unified product model (Raw Material + Finished Good)
- âœ… Vendor management with product linking
- âœ… 3-step Purchase workflow (PO â†’ Receipt â†’ Payment)
- âœ… Separate payment tracking for flexibility
- âœ… Complete vendor payable tracking
- âœ… Full audit trail for all purchases
- âœ… Complete list of all admin pages (45+ pages)

Ready for next topic discussion! ðŸ“‹


This PRD now includes the complete robust multi-level stock management system with:
- âœ… Warehouse stock management
- âœ… Agent stock with ADD/RETURN requests
- âœ… Discrepancy handling (Agent Holding vs Error tracking)
- âœ… Auto-transfer on low stock with notifications
- âœ… POS auto-creation for walk-in sales
- âœ… Granular permission-based feature access
- âœ… Complete audit trail for stock movements

Ready for next topic discussion! ðŸ“‹
