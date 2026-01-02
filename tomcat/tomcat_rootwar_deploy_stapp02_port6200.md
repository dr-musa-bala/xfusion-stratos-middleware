## Objective
- Install Tomcat on stapp02
- Configure port 6200
- Copy ROOT.war from jump host
- Deploy as ROOT (base URL): http://stapp02:6200

## Steps (with why)
1) SSH + root:
- `ssh steve@stapp02` (connect)
- `sudo -i` (admin permissions required)

2) Install + start Tomcat:
- `yum install -y tomcat tomcat-webapps tomcat-admin-webapps`
- `systemctl enable --now tomcat` (start now + start on boot)

3) Change port to 6200:
- edit `/etc/tomcat/server.xml`, set Connector port="6200"
- `systemctl restart tomcat` (apply config)
- `ss -lntp | grep 6200` (confirm listener)

4) Copy WAR from jump host:
- `scp /tmp/ROOT.war steve@stapp02:/tmp/ROOT.war`

5) Deploy as base URL:
- Put `ROOT.war` into Tomcat webapps directory.
- Remove default ROOT app if Tomcat default page appears.
- Restart Tomcat.

6) Validate:
- `curl http://localhost:6200` (on stapp02)
- `curl http://stapp02:6200` (from jump host)
- Put `ROOT.war` into Tomcat webapps directory.
- Remove default ROOT app if Tomcat default page appears.
- Restart Tomcat.

6) Validate:
- `curl http://localhost:6200` (on stapp02)
- `curl http://stapp02:6200` (on stapp02)
-
cat > tomcat/tomcat_rootwar_deploy_stapp02_port6200.md <<'EOF'
## Objective
- Install Tomcat on stapp02
- Configure port 6200
- Copy ROOT.war from jump host
- Deploy as ROOT (base URL): http://stapp02:6200

## Steps (with why)
1) SSH + root:
- `ssh steve@stapp02` (connect)
- `sudo -i` (admin permissions required)

2) Install + start Tomcat:
- `yum install -y tomcat tomcat-webapps tomcat-admin-webapps`
- `systemctl enable --now tomcat` (start now + start on boot)

3) Change port to 6200:
- edit `/etc/tomcat/server.xml`, set Connector port="6200"
- `systemctl restart tomcat` (apply config)
- `ss -lntp | grep 6200` (confirm listener)

4) Copy WAR from jump host:
- `scp /tmp/ROOT.war steve@stapp02:/tmp/ROOT.war`

5) Deploy as base URL:
- Put `ROOT.war` into Tomcat webapps directory.
- Remove default ROOT app if Tomcat default page appears.
- Restart Tomcat.

6) Validate:
- `curl http://localhost:6200` (on stapp02)
- `curl http://stapp02:6200` (from jump host)
- Put `ROOT.war` into Tomcat webapps directory.
- Remove default ROOT app if Tomcat default page appears.
- Restart Tomcat.

6) Validate:
- `curl http://localhost:6200` (on stapp02)
- `curl http://stapp02:6200` (on stapp02)
-5) Deploy as base URL:
- Put `ROOT.war` into Tomcat webapps directory.
- Remove default ROOT app if Tomcat default page appears.
- Restart Tomcat.

6) Validate:
- `curl http://localhost:6200` (on stapp02)
5) Deploy as base URL:
- Put 'ROOT.war
cat > tomcat/tomcat_rootwar_deploy_stapp02_port6200.md <<'EOF'
## Objective
- Install Tomcat on stapp02
- Configure port 6200
- Copy ROOT.war from jump host
- Deploy as ROOT (base URL): http://stapp02:6200

## Steps (with why)
1) SSH + root:
- `ssh steve@stapp02` (connect)
- `sudo -i` (admin permissions required)

2) Install + start Tomcat:
- `yum install -y tomcat tomcat-webapps tomcat-admin-webapps`
- `systemctl enable --now tomcat` (start now + start on boot)

3) Change port to 6200:
- edit `/etc/tomcat/server.xml`, set Connector port="6200"
- `systemctl restart tomcat` (apply config)
- `ss -lntp | grep 6200` (confirm listener)

4) Copy WAR from jump host:
- `scp /tmp/ROOT.war steve@stapp02:/tmp/ROOT.war`

5) Deploy as base URL:
- Put `ROOT.war` into Tomcat webapps directory.
- Remove default ROOT app if Tomcat default page appears.
- Restart Tomcat.

6) Validate:
- `curl http://localhost:6200` (on stapp02)
- `curl http://stapp02:6200` (from jump host)
- Put `ROOT.war` into Tomcat webapps directory.
- Remove default ROOT app if Tomcat default page appears.
- Restart Tomcat.

6) Validate:
- `curl http://localhost:6200` (on stapp02)
- `curl http://stapp02:6200` (on stapp02)
-
cat > tomcat/tomcat_rootwar_deploy_stapp02_port6200.md <<'EOF'
## Objective
- Install Tomcat on stapp02
- Configure port 6200
- Copy ROOT.war from jump host
- Deploy as ROOT (base URL): http://stapp02:6200

## Steps (with why)
1) SSH + root:
- `ssh steve@stapp02` (connect)
- `sudo -i` (admin permissions required)

2) Install + start Tomcat:
- `yum install -y tomcat tomcat-webapps tomcat-admin-webapps`
- `systemctl enable --now tomcat` (start now + start on boot)

3) Change port to 6200:
- edit `/etc/tomcat/server.xml`, set Connector port="6200"
- `systemctl restart tomcat` (apply config)
- `ss -lntp | grep 6200` (confirm listener)

4) Copy WAR from jump host:
- `scp /tmp/ROOT.war steve@stapp02:/tmp/ROOT.war`

5) Deploy as base URL:
- Put `ROOT.war` into Tomcat webapps directory.
- Remove default ROOT app if Tomcat default page appears.
- Restart Tomcat.

6) Validate:
- `curl http://localhost:6200` (on stapp02)
- `curl http://stapp02:6200` (from jump host)
- Put `ROOT.war` into Tomcat webapps directory.
- Remove default ROOT app if Tomcat default page appears.
- Restart Tomcat.

6) Validate:
- `curl http://localhost:6200` (on stapp02)
- `curl http://stapp02:6200` (on stapp02)
-5) Deploy as base URL:
- Put `ROOT.war` into Tomcat webapps directory.
- Remove default ROOT app if Tomcat default page appears.
- Restart Tomcat.

6) Validate:
- `curl http://localhost:6200` (on stapp02)
5) Deploy as base URL:
-5) Deploy as base URL:
- Put 'ROOT.war' into Tomcat webapps directory.
- Remove default ROOT app if Tomcat default page appears.
- Restart Tomcat.

6) Validate:
- 'curl http://localhost:6200' (on stapp02)
- 'curl http://stapp02:6200' (from jump host)
