How to create REST API WITH BASIC authentication?
Follow the following steps 
Go to restful services 
1. create modules
2. create template 
3. create handler using sql query with json format
4. create priviliges and assign your module to restful service

last step create user and assign priviliges of restful services


select APEX_WEB_SERVICE.make_rest_request(
  p_url     => 'https://lnkd.in/dK2_Zp6G',
  p_http_method => 'GET',
  p_username =>'khansoftware',
  p_password =>'khansoftware@#123'
 ) from dual;