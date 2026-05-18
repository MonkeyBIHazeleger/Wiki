---
topic: "SOAP Web Services Protocol"
created: "2026-05-05"
tags: ["soap", "protocol", "webservices", "enterprise", "xml"]
---

# SOAP Protocol

SOAP (Simple Object Access Protocol) is a protocol for exchanging structured information in the implementation of web services. It's widely used in enterprise and financial systems.

## What is SOAP?

SOAP is a formal, standardized protocol that:
- Uses XML as its message format
- Operates as a strict protocol with formal contracts (WSDL)
- Provides built-in standards like WS-Security
- Ensures ACID compliance and transactions
- Is language and platform-independent

## SOAP vs REST

| Feature | SOAP | REST |
|---------|------|------|
| Protocol | Formal specification | Architectural style |
| Message Format | XML | JSON, XML, etc. |
| Complexity | Complex, verbose | Simple, lightweight |
| Security | WS-Security built-in | HTTPS + custom auth |
| Statelessness | Can be stateful | Stateless |
| Performance | Heavier (XML) | Lighter (JSON) |
| Use Cases | Enterprise, banking | Web, mobile, APIs |
| Tooling | Integrated development | Multiple options |

## SOAP Message Structure

A SOAP message has three main parts:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap-envelope/">
  <!-- SOAP Header - Optional metadata -->
  <soap:Header>
    <Authentication xmlns="http://example.com/auth">
      <Username>user123</Username>
      <Password>secret</Password>
    </Authentication>
  </soap:Header>
  
  <!-- SOAP Body - Main message content -->
  <soap:Body>
    <GetUserRequest xmlns="http://example.com/services">
      <UserId>123</UserId>
    </GetUserRequest>
  </soap:Body>
</soap:Envelope>
```

## WSDL (Web Services Description Language)

WSDL defines the structure of SOAP services:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<definitions xmlns="http://schemas.xmlsoap.org/wsdl/"
             xmlns:tns="http://example.com/services"
             xmlns:xsd="http://www.w3.org/2001/XMLSchema"
             xmlns:soap="http://schemas.xmlsoap.org/wsdl/soap/">
  
  <!-- Define message types -->
  <message name="GetUserRequest">
    <part name="userId" type="xsd:integer"/>
  </message>
  
  <message name="GetUserResponse">
    <part name="user" type="tns:User"/>
  </message>
  
  <!-- Define port type (interface) -->
  <portType name="UserService">
    <operation name="GetUser">
      <input message="tns:GetUserRequest"/>
      <output message="tns:GetUserResponse"/>
    </operation>
  </portType>
  
  <!-- Define binding (protocol details) -->
  <binding name="UserServiceBinding" type="tns:UserService">
    <soap:binding style="document" transport="http://schemas.xmlsoap.org/soap/http"/>
    <operation name="GetUser">
      <soap:operation soapAction="GetUser"/>
      <input><soap:body use="literal"/></input>
      <output><soap:body use="literal"/></output>
    </operation>
  </binding>
  
  <!-- Define service (endpoint) -->
  <service name="UserService">
    <port name="UserServicePort" binding="tns:UserServiceBinding">
      <soap:address location="http://example.com/services/user"/>
    </port>
  </service>
</definitions>
```

## SOAP Request Example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap-envelope/">
  <soap:Header>
    <Authorization>Bearer token123</Authorization>
  </soap:Header>
  <soap:Body>
    <TransferFunds xmlns="http://example.com/banking">
      <FromAccount>ACC001</FromAccount>
      <ToAccount>ACC002</ToAccount>
      <Amount>1000.00</Amount>
      <Currency>USD</Currency>
    </TransferFunds>
  </soap:Body>
</soap:Envelope>
```

## SOAP Response Example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap-envelope/">
  <soap:Body>
    <TransferFundsResponse xmlns="http://example.com/banking">
      <Status>SUCCESS</Status>
      <TransactionId>TXN-2026-001</TransactionId>
      <Timestamp>2026-05-05T10:30:00Z</Timestamp>
      <NewBalance>9000.00</NewBalance>
    </TransferFundsResponse>
  </soap:Body>
</soap:Envelope>
```

## SOAP Fault (Error Response)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap-envelope/">
  <soap:Body>
    <soap:Fault>
      <faultcode>soap:Server</faultcode>
      <faultstring>Insufficient funds</faultstring>
      <detail>
        <Error xmlns="http://example.com/errors">
          <Code>INSUFFICIENT_BALANCE</Code>
          <Message>Account balance is insufficient for this transaction</Message>
          <CurrentBalance>500.00</CurrentBalance>
        </Error>
      </detail>
    </soap:Fault>
  </soap:Body>
</soap:Envelope>
```

## SOAP Web Services Standards

### WS-Security
Provides security for SOAP messages:
- Message encryption
- Digital signatures
- Authentication tokens
- Message integrity

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap-envelope/">
  <soap:Header>
    <Security xmlns="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd">
      <UsernameToken>
        <Username>user123</Username>
        <Password>secret</Password>
      </UsernameToken>
    </Security>
  </soap:Header>
  <soap:Body>
    <!-- message content -->
  </soap:Body>
</soap:Envelope>
```

### WS-Addressing
Provides endpoint identification:
- Decouples service endpoint from WSDL
- Enables asynchronous messaging
- Supports routing

### WS-ReliableMessaging
Guarantees message delivery:
- Exactly-once delivery
- Message ordering
- Retry mechanisms

### WS-AtomicTransaction
Ensures transactional integrity:
- ACID properties
- Two-phase commit
- Compensation protocols

## Advantages of SOAP

1. **High Security**: WS-Security standards built-in
2. **Standardized**: Formal protocol with clear specifications
3. **ACID Compliance**: Transaction support for critical operations
4. **Language Independent**: Works with any programming language
5. **Reliable**: Guaranteed message delivery options
6. **Enterprise Grade**: Used in banking, healthcare, government
7. **Strong Typing**: WSDL provides strict contracts

## Disadvantages of SOAP

1. **Complexity**: More complex to implement and debug
2. **Verbosity**: XML is heavier than JSON
3. **Performance**: Slower than REST due to XML processing
4. **Learning Curve**: Steeper learning curve than REST
5. **Overhead**: More computational resources needed
6. **Browser Support**: Not easily testable from browsers

## When to Use SOAP

- **Enterprise Applications**: Large organizations with strict requirements
- **Financial Systems**: Banks, payment processors needing security
- **Healthcare**: HIPAA-compliant systems requiring reliability
- **Government**: Highly regulated environments
- **Legacy Integration**: Existing SOAP infrastructure
- **High Security Needs**: Maximum security requirements
- **Transaction Support**: Need for atomic transactions

## When NOT to Use SOAP

- **Public APIs**: REST is more user-friendly
- **Mobile Applications**: Too much overhead
- **Real-time Apps**: REST is simpler for WebSockets
- **Microservices**: gRPC or REST better suited
- **IoT**: Lightweight protocols needed
- **Public Websites**: REST is standard

## Common Use Cases

### Financial Transactions
```xml
<ProcessPayment>
  <CardNumber>4532-1111-2222-3333</CardNumber>
  <Amount>99.99</Amount>
  <Currency>USD</Currency>
  <MerchantId>MERCHANT_001</MerchantId>
</ProcessPayment>
```

### Healthcare Records
```xml
<RetrievePatientRecords>
  <PatientId>P12345</PatientId>
  <DateRange>
    <Start>2026-01-01</Start>
    <End>2026-05-05</End>
  </DateRange>
  <RecordType>LAB_RESULTS</RecordType>
</RetrievePatientRecords>
```

### Insurance Claims
```xml
<SubmitClaim>
  <PolicyNumber>POL-2026-001</PolicyNumber>
  <ClaimAmount>5000.00</ClaimAmount>
  <ClaimType>MEDICAL</ClaimType>
  <Documents>
    <Document type="RECEIPT">receipt.pdf</Document>
    <Document type="DIAGNOSIS">diagnosis.pdf</Document>
  </Documents>
</SubmitClaim>
```

## Tools for SOAP Development

- **SoapUI**: Testing and mocking SOAP services
- **Apache Axis**: Java SOAP implementation
- **Apache CXF**: Java framework for web services
- **gSOAP**: C/C++ SOAP toolkit
- **PHP SoapClient**: PHP SOAP client/server
- **.NET WCF**: Windows Communication Foundation
