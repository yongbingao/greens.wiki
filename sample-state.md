{
  entities: {
    user:{
      1: {
        id: 1,
        username: "money",
        watchlist: 4,
        transactions: [1, 3] 
      }
    },
    transactions: {
      1: {
        id: 1,
        ticker: APPL,
        share: 100,
        purchase_price: 
        purchase_date:  
      },
      3: {
        id: 3,
        ticker: GOOG,
        share: ,
        purchase_price: 
        purchase_date:  
      }
    }
    watchlist: {
      4: {
        id: 4,
        tickers: [GOOG, NFLX, MSFT, GU, YHO, XHM] 
      }
    },
    companies: {
      1: {
        id:
        
      },
    },
    prices: {
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password"],
    transaction: ["share needs to be a whole number"],
  },
  session: { currentUserId: 7 }
}