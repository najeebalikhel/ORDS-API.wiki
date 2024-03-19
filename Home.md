select APEX_WEB_SERVICE.make_rest_request(
    p_url         => 'https://apex.oracle.com/pls/apex/najeeb/getcustomers/getCustomersRecords',
    p_http_method => 'GET',
    p_username =>'khansoftware',
    p_password =>'khansoftware@#123'
  ) from dual;



SELECT id, name, auth_flow, response_type, client_id, client_secret
FROM USER_ORDS_CLIENTS;
begin
 
  OAUTH.create_client(
    p_name            => 'big_partner_company',
    p_grant_type      => 'client_credentials',
    p_owner           => 'My company name',
    p_description     => 'A client for API integrations by the Big Partner Company',
    p_support_email   => 'najeebalikhel@gmail.com',
    p_privilege_names => 'getcustomerspriv'
  );
 
  OAUTH.grant_client_role(
    p_client_name     => 'big_partner_company',
    p_role_name       => 'customersrole'
  );
 
  commit;
 
end;