You can interact with your account to see details status as status , balance and transaction history 

To interact with your account , do the following 
####Create the gateway 
    IP2Gateway gateway = new IP2Gateway(Environment.SANDBOX, subscriptionId, accountId, username, password);
####Get account details  
    AccountDetails details =  gateway.getAccountDetails();
####Get transaction history 
    Transactions[] transactions =  gateway.getTransactions();