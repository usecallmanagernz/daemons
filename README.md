[![Python Lint](https://img.shields.io/github/actions/workflow/status/usecallmanagernz/daemons/pylint.yml?branch=master&label=python%20lint)](https://github.com/usecallmanagernz/daemons/actions/workflows/pylint.yml) [![Shell Check](https://img.shields.io/github/actions/workflow/status/usecallmanagernz/daemons/shellcheck.yml?branch=master&label=shell%20lint)](https://github.com/usecallmanagernz/daemons/actions/workflows/shellcheck.yml) [![Version](https://img.shields.io/github/v/tag/usecallmanagernz/daemons?color=blue&label=version&sort=semver)](https://github.com/usecallmanagernz/daemons/releases) [![Licence](https://img.shields.io/github/license/usecallmanagernz/daemons?color=red)](LICENSE)

# Security Daemons 

Services and clients that do security services for phones

* `tvsd` - Server that responds to TVS requests. 
* `tvsctl` - Mange the certificate database used by `tvsd`.
* `tvsc` - Client that can send TVS requests. 
* `capfd` - Server that responds to CAPF requests.
* `capfctl` - Manage the device database used by `capfd`
* `capfc` - Client that can send CAPF requests.

See [Trust Verification](https://usecallmanager.nz/trust-verification.html) and
[Certificate Enrollment](https://usecallmanager.nz/certificate-enrollment.html)
for example usage.

## Requirements

The following non-standard Python modules are required: `crytography`.

You can use the packages provided by your OS distribution or run
`sudo pip3 install -r requirements.txt` to satisfy those dependancies.

## TVS Installation

The following commands are for Ubuntu, you may need to adjust some
them for a different distributions.

### Create User, Paths and Install Programs

```
sudo useradd tvs -d /var/lib/tvs -s /usr/sbin/nologin
sudo mkdir -p /var/lib/tvs
sudo chown tvs:tvs /var/lib/tvs
sudo cp tvsctl tvsc /usr/local/bin
sudo cp tvsd /usr/local/sbin
```

Optionally, install the bash tab-completion helpers.

```
sudo cp bash_completion \
    /etc/bash_completion.d/usecallmanagernz-daemons
```

### Add Certificates to Database using tvsctl

See https://usecallmanager.nz/trust-verification.html#tvsctl

```
sudo -u tvs /usr/local/bin/tvsctl add /etc/ssl/private/sast.pem \
    --sast /var/lib/tvs/tvs.sqlite3

sudo -u tvs /usr/local/bin/tvsctl add /etc/asterisk/keys/asterisk.pem \
    --ccm /var/lib/tvs/tvs.sqlite3

sudo -u tvs /usr/local/bin/tvsctl add /etc/apache2/ssl-certs/apache.pem \
   --app-server /var/lib/tvs/tvs.sqlite3

...
```

### Enable systemd Service

```
sudo cp systemd.tvs.service /etc/systemd/system/tvs.service
sudo systemctl daemon-reload
sudo systemctl enable tvs
sudo systemctl start tvs
```

### Show Service Logs

To see the output from the service run the following command.

```
journalctl -u tvs
```

## CAPF Installation

The following commands are for Ubuntu, you may need to adjust some
them for a different distributions.

### Create User, Paths and Install Programs

```
sudo useradd capf -d /var/lib/capf -s /usr/sbin/nologin
sudo mkdir -p /var/lib/capf
sudo chown capf:capf /var/lib/capf
sudo cp capfctl capfc /usr/local/bin
sudo cp capfd /usr/local/sbin
```

Optionally, install the bash tab-completion helpers.

```
sudo cp bash_completion \
    /etc/bash_completion.d/usecallmanagernz-daemons
```

### Add Devices to Database using capfctl

See https://usecallmanager.nz/certificate-enrollment.html#capfctl

```
sudo -u capf /usr/local/bin/capfctl install SEP58971ECC97C1 \
  --password 1234 /var/lib/capf/capf.sqlite3

sudo -u capf /usr/local/bin/capfctl install SEP58971ECD8532 \
  --key-size 4096 /var/lib/capf/capf.sqlite3

...
```

### Enable systemd Service

```
sudo cp systemd.capf.service /etc/systemd/system/capf.service
sudo systemctl daemon-reload
sudo systemctl enable capf
sudo systemctl start capf
```

### Show Service Logs

To see the output from the service run the following command.

```
journalctl -u capf
```

## Upgrading Databases

The databases generated older versions of `tvsctl` and `capfctl` utilities need
to be modified to work with newer versions. To upgrade the databases run the
following commands:

### tvs.sqlite3

**1.x** to **2.x**:

```
sqlite3 /var/lib/tvs/tvs.sqlite3 'UPDATE certificates SET ttl = 86400 WHERE ttl IS NULL;'
```

### capf.sqlite3

**1.x** to **2.x**

```
sqlite3 /var/lib/capf/capf.sqlite3 \
  'ALTER TABLE devices ADD COLUMN curve TEXT;'
sqlite3 /var/lib/capf/capf.sqlite3 \
  'UPDATE devices SET operation = LOWER(operation);'
```

**2.x** to **3.x**

```
sqlite3 /var/lib/capf/capf.sqlite3 \
  'ALTER TABLE devices ADD COLUMN authentication TEXT;'
sqlite3 /var/lib/capf/capf.sqlite3 \
  'UPDATE devices SET authentication = CASE WHEN LENGTH(password) THEN "password" ELSE "no password" END;'
```

**3.x** to **4.x**

```
sqlite3 /var/lib/capf/capf.sqlite3 \
  'ALTER TABLE devices RENAME COLUMN curve TO curve_name;'
sqlite3 /var/lib/capf/capf.sqlite3 \
  'UPDATE devices SET curve_name = "secp256r1" WHERE curve_name = "secp256k1";'
sqlite3 /var/lib/capf/capf.sqlite3 \
  'UPDATE devices SET curve_name = "secp384r1" WHERE curve_name = "secp384p1";'
```

**4.x** to **5.x**:

```
sqlite3 /var/lib/capf/capf.sqlite3 \
  'ALTER TABLE devices RENAME COLUMN operation TO command;'
```
