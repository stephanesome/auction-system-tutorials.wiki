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
**Precondition:** Registered User is signed in (see the Sign In use case)  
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