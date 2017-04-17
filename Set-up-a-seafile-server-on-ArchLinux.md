# Setup Seafile

1. Install the `seafile-server` package. The package is available on AUR and also in the ArchlinuxCN repo. As of writing, the latest version is 6.0.9.

2. Create `seafile` user

    ```bash
    useradd -m -r -d /srv/seafile -s /usr/bin/nologin seafile
    ```

3. Create the base directory in `/srv/seafile`, e.g. `/srv/seafile/example.com`.

    Switch to it and switch to the `seafile` user.

4. Set seahub version e.g. `SEAFILE_SERVER_VERSION=6.0.9` (This variable is only for used with the download command below)

5. Download and extract seahub

    ```bash
    wget -P seafile-server https://github.com/haiwen/seahub/archive/v$SEAFILE_SERVER_VERSION-server.tar.gz
    tar -xz -C seafile-server -f seafile-server/v$SEAFILE_SERVER_VERSION-server.tar.gz
    mv seafile-server/seahub-$SEAFILE_SERVER_VERSION-server seafile-server/seahub
    ```

6. Run `seafile-admin setup` in the domain directory

    Answer all the questions. Most of the settings can be left as default.

7. Configure seafile

    1. For using HTTPS, update the `SERVICE_URL` in `conf/ccnet.conf` and add `FILE_SERVER_ROOT = 'https://example.com/seafhttp'` to `conf/seahub_settings.py` (replace `example.com` with the actual domain name)

    2. Set timezone and site name in `conf/seahub_settings.py`.

        Corresponding variable names are `SITE_TITLE` and `TIME_ZONE`.

8. Start and enable the systemd unit, e.g. `systemctl start seafile-server@example.com` and `systemctl enable seafile-server@example.com`

9. Create admin user by running `seafile-admin create-admin`

# Configure nginx

Config file

```
server {
    listen <ip>:80;
    server_name <domainname>;

    proxy_set_header X-Forwarded-For $remote_addr;

    location / {
        fastcgi_pass    127.0.0.1:8000;
        fastcgi_param   SCRIPT_FILENAME     $document_root$fastcgi_script_name;
        fastcgi_param   PATH_INFO           $fastcgi_script_name;

        fastcgi_param    SERVER_PROTOCOL        $server_protocol;
        fastcgi_param   QUERY_STRING        $query_string;
        fastcgi_param   REQUEST_METHOD      $request_method;
        fastcgi_param   CONTENT_TYPE        $content_type;
        fastcgi_param   CONTENT_LENGTH      $content_length;
        fastcgi_param    SERVER_ADDR         $server_addr;
        fastcgi_param    SERVER_PORT         $server_port;
        fastcgi_param    SERVER_NAME         $server_name;
        fastcgi_param   REMOTE_ADDR         $remote_addr;

        access_log      /var/log/nginx/seahub.access.log;
        error_log       /var/log/nginx/seahub.error.log;
        fastcgi_read_timeout 36000;
    }

    location /seafhttp {
        rewrite ^/seafhttp(.*)$ $1 break;
        proxy_pass http://127.0.0.1:8082;
        client_max_body_size 0;
        proxy_connect_timeout  36000s;
        proxy_read_timeout  36000s;
        proxy_send_timeout  36000s;
        send_timeout  36000s;
    }

    location /media {
        root /srv/seafile/<domainname>/seafile-server/seahub;
    }
}
```

Replace `<ip>` and `<domainname>` with actual values.

Note that this config file does not use HTTPS. It'll be done automatically by certbot.

# Setup HTTPS

1. Install `certbot` and `certbot-nginx`

2. Run `certbot --nginx`.

3. Update certificates automatically

    1. Create `/etc/systemd/system/certbot.service`

        ```
        [Unit]
        Description=Let's Encrypt renewal

        [Service]
        Type=oneshot
        ExecStart=/usr/bin/certbot renew --quiet --agree-tos
        ExecStartPost=/bin/systemctl reload nginx.service
        ```

    2. Create `/etc/systemd/system/certbot.timer`

        ```
        [Unit]
        Description=Daily renewal of Let's Encrypt's certificates

        [Timer]
        OnCalendar=daily
        RandomizedDelaySec=1day
        Persistent=true

        [Install]
        WantedBy=timers.target
        ```

    3. Enable and start `certbot.timer`

# Troubleshooting

1. CSS not loading.

    * Check if the directory for `/media` is set correctly in `nginx.conf`
    * Clear `/tmp/seahub_cache` (Especially if seahub was reinstalled).
