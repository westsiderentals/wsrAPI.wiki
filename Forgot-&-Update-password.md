#Forgot password 
http://www.westsiderentals.com/api/forgotPassword.cfc?wsdl
request password

+ Full Request Password
```sh
<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns="http://api" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
   <soap:Body>
      <forgotPassword>
         <email>richard@westsiderentals.com</email>
         <secretShake>secretShake</secretShake>
      </forgotPassword>
   </soap:Body>
</soap:Envelope>
```

+ Response 
```sh
success
```

#Change password 
http://www.westsiderentals.com/api/setChangePassword.cfc?wsdl
change password

+ Change password
```sh
<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns="http://api" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
   <soap:Body>
      <changePassword>
         <username>richardtest</username>
         <password>richard</password>
         <newPassword>newman</newPassword>
         <secretShake>secretShake</secretShake>
      </changePassword>
   </soap:Body>
</soap:Envelope>
```

+ Response 
```sh
success
```
