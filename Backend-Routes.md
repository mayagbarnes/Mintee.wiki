# Backend Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### **`users`**
* `GET /api/users` - Returns the user's dashboard of all accounts
* `POST /api/users` - Sign up

### **`session`**
* `POST /api/session` - Log In
* `DELETE /api/session` - Log Out

### **`accounts`**
* `GET /api/accounts` - Returns relevant accounts (filtered by data/params)
* `GET /api/account/:id` - Returns specific account information
* `POST /api/accounts` - Creates an account
* `PATCH /api/accounts/:id` - Edits an account
* `DELETE /api/accounts/:id` - Removes an account

### **`transactions`**
* `GET /api/transactions` - Returns relevant transactions (filtered by data/params)
* `GET /api/transactions/:accountId` - Returns transactions for a particular account
* `POST /api/transactions` - Creates a transaction
* `PATCH /api/transactions/:id` - Edits a transaction

### **`investments`**
* `GET /api/investments` - Returns relevant investments (filtered by data/params)
* `GET /api/investments/:accountId` - Returns investments for a particular account

