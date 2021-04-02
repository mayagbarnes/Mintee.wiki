# Backend Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### **`users`**
* `GET /api/users` - returns the user's dashboard of all account
* `POST /api/users` - sign up

### **`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### **`accounts`**
* `GET /api/accounts` - returns relevant accounts (filtered by data/params)
* `GET /api/account/:id` - returns account
* `POST /api/accounts` - creates a account
* `PATCH /api/accounts/:id` - edit a account
* `DELETE /api/accounts/:id` - remove a account

### **`transactions`**
* `GET /api/transactions` - returns relevant transactions (filtered by data/params)
* `GET /api/transactions/:accountId` - returns transactions for a particular account
* `POST /api/transactions` - creates a transaction
* `PATCH /api/transactions/:id` - edit a transaction

### **`investments`**
* `GET /api/investments` - returns relevant investments (filtered by data/params)
* `GET /api/investments/:accountId` - returns investments for a particular account


