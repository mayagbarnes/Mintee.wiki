# Sample State

```js
{
  entities: {
    accounts: {
      1: {
        id: 1,
        account_name: "Checking Account 1",
        institution: "Bank of America",
        category: "Cash",
        balance: 1000.00,
        userId: 1,
      },
      2: {
        id: 2,
        account_name: "Mortgage",
        institution: "Bank of America",
        category: "Loan",
        balance: -200000.00,
        userId: 1,
      },
      3: {
        id: 3,
        account_name: "Individual Inv Acct",
        institution: "Charles Schwab",
        category: "Investment",
        balance: 50000.00,
        userId: 2,
      }
    },
    transactions: {
      1: {
        id: 1,
        description: "February Internet",
        category: "Bills & Utilities",
        amount: 50.00,
        date: 2/5/2021,
        accountId: 25,
      },
      2: {
        id: 2,
        description: "July Mortgage Payment",
        category: "Home",
        amount: -2000.00,
        date: 7/1/2021,
        accountId: 12,
      },
      3: {
        id: 2,
        description: "March Paycheck",
        category: "Home",
        amount: 3500.00,
        date: 3/15/2021,
        accountId: 4,
      }
    },
    investments: {
      1: {
        id: 1,
        inv_name: "Apple",
        price: 120.25,
        shares: 25,
        price_paid: 100.00,
        market_value: 3006.25,
        change: 506.25,
        accountId: 25,
      },
      2: {
        id: 1,
        inv_name: "VOO",
        price: 350.50,
        shares: 5,
        price_paid: 325.00,
        market_value: 1752.50,
        change: 127.50,
        accountId: 2,
      },
      3: {
        id: 1,
        inv_name: "401k",
        price: 0,
        shares: 0,
        price_paid: 0,
        market_value: 7500.00,
        change: 7500.00,
        accountId: 46,
      }
    },
    users: {
      3: {
        id: 3,
        username: "budgeter"       
      },
      7: {
        id: 7,
        username: "mintloverr"
      }
    },
  },
  errors: {
    login: ["Hmm. That didn't work. Incorrect username/password"],
    accountForm: ["Account category must be selected from dropdown menu"],
    transactionForm: ["Transaction description cannot be blank"]
  },
  session: { currentUserId: 1 }
}
```