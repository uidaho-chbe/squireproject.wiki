Default Server config for squireproject.com:
`server {`
	`listen   80;`
	`listen   [::]:80;`
	`listen   443 default ssl;`

	`server_name www.squireproject.com squireproject.com;`

	`ssl_certificate      /etc/nginx/ssl/star_squireproject_com.crt;`
	`ssl_certificate_key  /etc/nginx/ssl/star_squireproject_com.key;`
	`ssl_dhparam          /etc/nginx/ssl/dhparam.pem;`
	`ssl_protocols TLSv1 TLSv1.1 TLSv1.2;`
	`ssl_prefer_server_ciphers on;`
	`ssl_ciphers "EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH";`
	`ssl_ecdh_curve secp384r1; # Requires nginx >= 1.1.0`
	`ssl_session_cache shared:SSL:10m;`
	`ssl_stapling on; # Requires nginx >= 1.3.7`
	`ssl_stapling_verify on; # Requires nginx => 1.3.7`
	`resolver 8.8.8.8 8.8.4.4 valid=300s;`
	`resolver_timeout 5s;`
	`add_header Strict-Transport-Security "max-age=63072000; includeSubdomains; preload";`
	`add_header X-Frame-Options DENY;`
	`add_header X-Content-Type-Options nosniff;`

	`if ($ssl_protocol = "") {`
	   `rewrite ^   https://$server_name$request_uri? permanent;`
	`}`

	`root /home/squire/public;`
	`index index.php index.html index.htm;`

	`location / {`
		`try_files $uri $uri/ =404;`
	`}`

	`error_page 404 /404.html;`
	`error_page 500 502 503 504 /50x.html;`
	`location = /50x.html {`
		`root /usr/share/nginx/html;`
	`}`

	`location ~ \.php$ {`
		`try_files $uri =404;`
		`fastcgi_split_path_info ^(.+\.php)(/.+)$;`
		`fastcgi_pass unix:/var/run/php5-fpm.sock;`
		`fastcgi_index index.php;`
		`fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;`
		`include fastcgi_params;`
	`}`
`}`

Config for USER.squireproject.com:
`server {`
	`listen   80;`
	`listen   [::]:80;`
	`listen   443 default ssl;`

	`server_name ~^(.*)\.squireproject\.com$ ;`

	`ssl_certificate      /etc/nginx/ssl/star_squireproject_com.crt;`
	`ssl_certificate_key  /etc/nginx/ssl/star_squireproject_com.key;`
	`ssl_dhparam          /etc/nginx/ssl/dhparam.pem;`
	`ssl_protocols TLSv1 TLSv1.1 TLSv1.2;`
	`ssl_prefer_server_ciphers on;`
	`ssl_ciphers "EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH";`
	`ssl_ecdh_curve secp384r1; # Requires nginx >= 1.1.0`
	`ssl_session_cache shared:SSL:10m;`
	`ssl_stapling on; # Requires nginx >= 1.3.7`
	`ssl_stapling_verify on; # Requires nginx => 1.3.7`
	`resolver 8.8.8.8 8.8.4.4 valid=300s;`
	`resolver_timeout 5s;`
	`add_header Strict-Transport-Security "max-age=63072000; includeSubdomains; preload";`
	`add_header X-Frame-Options DENY;`
	`add_header X-Content-Type-Options nosniff;`

	`if ($ssl_protocol = "") {`
	   `rewrite ^   https://$server_name$request_uri? permanent;`
	`}`

	`root /home//squireproject/public;`
	`index index.php index.html index.htm;`
	
	`access_log /var/log/nginx/.access.log;`
	`error_log /var/log/nginx/.error.log;`

	`location / {`
		`try_files $uri $uri/ =404;`
	`}`

	`error_page 404 /404.html;`
	`error_page 500 502 503 504 /50x.html;`
	`location = /50x.html {`
		`root /usr/share/nginx/html;`
	`}`

	`location ~ \.php$ {`
		`try_files $uri =404;`
		`fastcgi_split_path_info ^(.+\.php)(/.+)$;`
		`fastcgi_pass unix:/var/run/php5-fpm.sock;`
		`fastcgi_index index.php;`
		`fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;`
		`include fastcgi_params;`
	`}`
`}`