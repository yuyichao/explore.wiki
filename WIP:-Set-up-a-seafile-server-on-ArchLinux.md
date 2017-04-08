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

7. For using HTTPS, update the `SERVICE_URL` in `conf/ccnet.conf` and add `FILE_SERVER_ROOT = 'https://example.com/seafhttp'` to `conf/seahub_settings.py` (replace `example.com` with the actual domain name)

8. Start and enable the systemd unit, e.g. `systemctl start seafile-server@example.com` and `systemctl enable seafile-server@example.com`

9. Create admin user by running `seafile-admin create-admin`

# Setup HTTPS

1. Install `certbot` and `certbot-nginx`

2. Run `certbot --nginx`
