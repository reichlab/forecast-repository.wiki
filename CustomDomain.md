This page summarizes how we set up the custom domain [https://www.zoltardata.com/](https://www.zoltardata.com/) to link
to the internal [reichlab-forecast-repository.herokuapp.com](https://reichlab-forecast-repository.herokuapp.com/) Heroku 
site.


# Overview

Zoltar is a [Django](https://www.djangoproject.com/) -based web app that's hosted at [Heroku](https://heroku.com/). The
Heroku app name is _reichlab-forecast-repository_ (that choice predates our decision to name the app _Zoltar_), which
Heroku serves by convention at [reichlab-forecast-repository.herokuapp.com](https://reichlab-forecast-repository.herokuapp.com/).
To get the custom domain [https://www.zoltardata.com/](https://www.zoltardata.com/) to link to it, we had to configure
two other services to work with the Heroku site ([namecheap.com/](https://www.namecheap.com) and
[dnsimple.com](https://dnsimple.com)). Briefly, their roles:

- Heroku: The web app itself (Django, Heroku Postgres, Heroku Redis, Heroku Scheduler)
- Namecheap: Domain registrar for zoltar.com
- DNSimple: DNS host

While Namecheap provides a default DNS service, we had to use a dedicated one to get SSL (certificates, etc.) to work.
We chose DNSimple for that.

Configurations of all three are documented below.


# Heroku 

_Domains and certificates_ section of the [settings dashboard](https://dashboard.heroku.com/apps/reichlab-forecast-repository/settings):

- **Domain**: You have multiple custom domains enabled
- **SSL**: Your certificate is automatically managed

Domain Name        | DNS Target                      
------------------ | --------------------------------
www.zoltardata.com | www.zoltardata.com.herokudns.com
zoltardata.com     | zoltardata.com.herokudns.com    


# Namecheap

_Nameservers_ section of the _Domain_ tab on the [dashboard](https://ap.www.namecheap.com/domains/domaincontrolpanel/zoltardata.com/domain):

Selected option: **Custom DNS**:

- ns1.dnsimple.com
- ns2.dnsimple.com
- ns3.dnsimple.com
- ns4.dnsimple.com


# DNSimple

[Record editor](https://dnsimple.com/a/91354/domains/zoltardata.com/records) page:

Type  | Name               | Content
----- | ------------------ | -------------------------------------------------------------------
ALIAS | zoltardata.com     | zoltardata.com.herokudns.com
CNAME | www.zoltardata.com | www.zoltardata.com.herokudns.com
NS    | zoltardata.com     | ns3.dnsimple.com
NS    | zoltardata.com     | ns4.dnsimple.com
NS    | zoltardata.com     | ns2.dnsimple.com
NS    | zoltardata.com     | ns1.dnsimple.com
SOA   | zoltardata.com     | ns1.dnsimple.com admin.dnsimple.com 1551978783 86400 7200 604800 300
TXT   | zoltardata.com     | ALIAS for zoltardata.com.herokudns.com

