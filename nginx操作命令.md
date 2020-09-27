# return 
return 301 https://$host$request_uri;

# rewrite
rewrite ^(.*)$ https://$host$1 permanent;