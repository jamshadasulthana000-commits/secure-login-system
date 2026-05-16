# Security Test Cases

## STC01 - SQL Injection Test
Input: ' OR '1'='1  
Expected: Input should be rejected  
Result: Pass

## STC02 - XSS Attack Test
Input: <script>alert("test")</script>  
Expected: Script should not execute  
Result: Pass

## STC03 - Weak Input Handling
Input: Special characters and empty payloads  
Expected: System should sanitize input  
Result: Pass