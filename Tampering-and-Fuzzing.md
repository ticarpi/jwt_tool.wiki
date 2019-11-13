# Tampering and Fuzzing

## Tampering
Once you have a successful exploit you can tamper with the Payload data to attempt various attacks.
These may include changing a username or user ID to take over another account, it might be adjusting your role list on an application, it might involve enabling admin properties. Just look at the available claims and see what you can do with them.  
*Use jwt_tool's -T flag to enter the interactive Tamper mode and mess with Header and Payload claims and a raft of signing methods/attacks*

## Fuzzing
Changing existing claims to various values, invalidating them, changing from int to string etc. are all good ways to cause the service to fail to correctly parse the JWT. This may prompt error messages or other unexpected results.  
Fuzzing is also useful for testing out injection attacks into Payload claims: such as XSS and SQLi attacks.  
The Fuzzing mode for `jwt_tool` is still in development (with options for multiple signing methods), but in the meanwhile you can use Burp Intruder to perform these attacks:  
* Load a request with a JWT into Intruder
* *Clear* the suggested Payload Positions
* Base64 decode either the Header or Payload section of the JWT
* Highlight the full decoded claim you wish to attack, copy it to your clipboard, and then *Add* it as a Payload Position (see fig. 1.1)  
* In the *Payloads* tab select the list you want to use to FUZZ the claim with
* Under *Payload processing* section:
  * Click the *Add* button. Select *Add prefix* and then paste the JWT section **up until** the value you want to fuzz (e.g. ***{"login":"***)
  * Click the *Add* button. Select *Add suffix* and then paste the JWT section **after** the value you want to fuzz (e.g. ***"}***)
  * Click the *Add* button. Select *Encode* and then *Base64*
  * Click the *Add* button. Select *Match/replace* and then enter an equals sign (=) in the *Match regex* field, and leave the *Replace with* field blank (see fig 1.2)
* Click *Start attack* (see fig 1.3)

![intruder_fuzz_01_addposition](https://user-images.githubusercontent.com/57728093/68803143-160b9280-0657-11ea-8d9c-605ef2440f96.png)  
(fig 1.1)  

![intruder_fuzz_02_payloadprocessing](https://user-images.githubusercontent.com/57728093/68803146-173cbf80-0657-11ea-9495-fa2b58c81fc9.png)  
(fig 1.2)  

![intruder_fuzz_03_start](https://user-images.githubusercontent.com/57728093/68803149-19068300-0657-11ea-9d78-7047be4fa0ad.png)  
(fig 1.3)  


### Ideas for further fuzzing
Why not try parameter pollution by injecting duplicate claims?  
Maybe you could move a claim from Header to Payload block or vice-versa?  
How about injecting other common claims?  
What about adding claims for other variables or parameters you've seen in the application?  
