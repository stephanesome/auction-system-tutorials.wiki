## Create Account
**Actor:** User  
**Steps**  
1. User selects to create an account
1. System asks for the user's information (User Name, Password, Email, Credit Card Information (optional))
1. User submits the information
1. System presents the user's their account information  

**Postcondition:** New activated User Account is added

___

## Update Account 
**Actor:** Registered User  
**Precondition:** Registered User is signed in (see the [Sign In](https://github.com/stephanesome/auction-system-tutorials/wiki/Use-Case-Details#sign-in) use case)  
**Steps**  
1. User selects to update  the information maintained in their account
1. System presents the existing information in an updatable form
1. User performs the updates and submits the new account information
1. System updates User's account 

**Alternatives**  
*A1.* Occurs at Step 3. If a new credit card information is entered and there is a  pending payment notice  
  1. System submits a payment request to the Credit Processor for the pending payment
  2. If payment request is successful, System removes the pending payment notice
  3. System updates User's account

**Postcondition:** New activated User Account is added

___

## Deactivate  Account
**Actor:** Registered User  
**Precondition:**  Registered User is signed in (see the [Sign In](https://github.com/stephanesome/auction-system-tutorials/wiki/Use-Case-Details#sign-in) use case)   
**Steps**  
1. Registered user selects to deactivate their account
2. System asks to confirm the deactivation
3. User confirms the deactivation
4. System sends an e-mail notifying the User of the account deactivation

**Alternatives**  
*A1.* Occurs at Step 1. If there are any auctions in progress for the account, or the User has any pending payments  
1. System notifies the User that the account cannot be deactivated

**Postcondition:** User account was deactivated 

___

## Create Auction
**Actor:** Seller  
**Precondition:** Seller is signed in and Seller doesn't have any pending payment     
**Steps**
1. Seller selects to create an auction
2. System asks for auction information and optional credit card information
3. Seller submits information
4. System adds new auction to Seller's list of active auctions  

**Postcondition:** A new auction is added to the Seller's auctions

___

## Close Auction
**Actor:** Internally initiated  
**Precondition:** Auction end time is reached  
**Steps**
1. System marks the auction as closed
2. System submits a payment request to the Credit Processor to  collects the transaction fee from the Seller's account
3. System sends an e-mail notifying the Buyer that is the auction winner
4. System sends an e-mail notifying the Seller that the auction has been closed 

**Alternatives**  
*A1.* Occurs at step 1.  After marking the auction as closed, if no bids have been posted for this auction
1. System sends an e-mail notifying the Seller  that the auction has been closed, but that there were no bids posted for it

*A2.* Occurs at step 1. After the system marks the auction as closed, if the system is unable to collect the transaction fee from the Seller's credit card account (for example, the Credit Processor  Service  responds to the request with a message such as "insufficient credit")
1. System adds a pending payment notice to the Seller's account
2. The system sends an e-mail notifying  the Seller that the transaction fee could not be collected

___

## Place Bid
**Actor:** Buyer  
**Precondition:** Buyer is signed in, has no pending payment and is browsing the auction catalog  
**Steps**  
1. Buyer selects and auction item
2. Buyer specifies bid information and places a bid on the selected auction 
3. System creates a bid for the auction and adds the bid to the buyer’s list of bids

**Postcondition:** New bid added to the selected auction and Buyer

___

## Sign In
**Actor:** User   
**Precondition:** Registered User is not signed in  
**Steps**  
1. User supplies a username and password  for signing-in
2. System presents the user’s account information – including pending payment information, all the user’s currently open auctions (Seller) and provide access to account management functions 
3. System logs a successful login attempt

**Alternatives**  
*A1.* Occurs at step 1. If the entered username/password doesn't match a registered user  
  1. The System notifies the user of the wrong username/password entry.
  2. The System logs a failed login attempt

**Postcondition:** Registered User is signed in

___

## Sign Out
**Actor:** Registered  User   
**Precondition:** Registered User is signed in  
**Steps**  
  1. User selects to sign-out
  2. System logs the user out

___

## Browse Auction Catalog
**Actor:** User  
**Precondition:** System Main page is shown  
**Steps**  
1. User specifies a search category
2. System displays all current auctions matching the search criteria

**Alternatives**  
*A1.* Occurs at Step 1. If no search category is provided  
  1. System displays all current auctions 

**Postcondition:** Auctions are being displayed