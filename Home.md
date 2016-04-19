**Welcome to the tkl-nomadic-odoo wiki!**
-------------

TurnkeyLinux Odoo App is now available.
https://www.turnkeylinux.org/odoo 
------------
**Latest Build:**  
(Update to 2016)

We are attempting to keep our "dev-new" (active master) and "master" (shadow master function) inline with TKL-Odoo Master.  Other branches here have been used for development and have interesting aspects to them, but are not "in use" per say.
Active Master Branch is "dev-new"  
"master" is a "shadow master", ie, active work is done in "dev-new" then merged into "master"

Additional OCA Modules visible in stale branch "dev-new1"
Relatively easy to add Modules by issuing MKDIR Commands, updating openerp-server addon's folder and running Git Pulls into new folders (generally OCA Gits)
(Will update this with better information, and start making a Multi-Page Wiki here)

**List of Python Dependencies for Odoo**  9-1-15
(verify current)

**Module	Reference	Sequence	Source	Version**

* python-psycopg2 	Odoo says - the most popular PostgreSQL adapter for the Python programming language.	1	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-lxml 	lxml is the most feature-rich and easy-to-use library for working with XML and HTML in the Python language.	2	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-gdata	Google Data Python client library	3	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-mako 	Fast and lightweight templating for the Python platform.	4	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-pychart 	library for creating high quality Encapsulated Postscript, PDF, PNG, or SVG charts.	5	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-pybabel 	tools for internationalizing Python applications	7	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-dateutil 	dateutil : provides powerful extensions to the standard datetime module, available in Python 2.3+.	8	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-openid 	OpenID authentication support for servers and consumers	9	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-imaging 	Provides image processing functionality and supports many file formats.	10		Odoo 8 Dependencies
* python-psutil 		11		Odoo 8 Dependencies
* python-docutils 		12		Odoo 8 Dependencies
* python-unittest2 		13		Odoo 8 Dependencies
* python-mock 		14		Odoo 8 Dependencies
* python-jinja2	A small but fast and easy to use stand-alone template engine written in pure python.	15		Odoo 8 Dependencies
* python-mock 		16		Odoo 8 Dependencies
* python-pydot	provides a full interface to create, handle, modify and process graphs in Graphviz's dot language.	19	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-pyparsing	library for parsing Python code	20	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-reportlab	The ReportLab Toolkit is the time-proven, ultra-robust, open-source engine for programmatically creating PDF documents and forms the foundation of RML. It also contains a library for creating platform-independent vector graphics. It is a fast, flexible, cross-platform solution written in Python.	21	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-simplejson	simple, fast, extensible JSON encoder/decoder	22	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-tz	World Timezone Definitions for Python	23	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-vatnumber	module to validate VAT numbers for European countries	24	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-vobject	VObject simplifies the process of parsing and creating iCalendar and vCard objects.	25	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-webdav	WebDAV server implementation in Python	26	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-werkzeug	collection of utilities for WSGI applications	27	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-xlwt	module for reading/writing Microsoft Excel spreadsheet files	28	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-yaml	YAML parser and emitter for Python.	29	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-zsi	Zolera Soap client infrastructure	30	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* Python-pypdf		31		Odoo 8 Dependencies
* python-imaging		32		Odoo 8 Dependencies
* python-passlib		33		Odoo 8 Dependencies
* python-requests 		34		Odoo 8 Dependencies
* python-decorator 		35		Odoo 8 Dependencies
* python-dev	header files and a static library for Python (default). Header files, a static library and development tools for building Python modules, extending the Python .	36		Odoo 8 Dependencies
* python-setuptools	Easily download, build, install, upgrade, and uninstall Python packages.	37		Odoo 8 Dependencies
* python-reportlab-accel		38		Odoo 8 Dependencies
* python-egenix-mxdatetime		39		Odoo 8 Dependencies
* python-mock		42		Odoo 8 Dependencies
* python-psutil		44		Odoo 8 Dependencies
* python-paramiko		45		Odoo 8 Dependencies
* poppler-utils	This package contains command line utilities (based on Poppler) for getting information of PDF documents, convert them to other formats, or manipulate them:	46		Odoo 8 Dependencies
* python-pdftools	Scale and tile PDF images/pages to print on multiple pages	47		Odoo 8 Dependencies
* antiword	Converts MS Word files to text, PS, PDF and XML	48	https://www.odoo.com/forum/help-1/question/how-to-install-odoo-from-github-on-ubuntu-14-04-for-testing-purposes-only-ie-not-for-production-52627	Odoo 8 Dependencies
* python-crypto		49		Odoo 8 Dependencies
* python-egenix-mxtools		50		Odoo 8 Dependencies
* python-httplib2		51		Odoo 8 Dependencies
* python-keyring		52		Odoo 8 Dependencies
* python-launchpadlib		53		Odoo 8 Dependencies
* python-lazr.restfulclient		54		Odoo 8 Dependencies
* python-lazr.uri		55		Odoo 8 Dependencies
* python-oauth		56		Odoo 8 Dependencies
* python-wadllib		57		Odoo 8 Dependencies
* python-xdg		58		Odoo 8 Dependencies
* python-zope.interface		59		Odoo 8 Dependencies
* python-beautifulsoup		60		Odoo 8 Dependencies
* python-decorator		61		Odoo 8 Dependencies
* python-requests		62		Odoo 8 Dependencies
* python-bs4		64		Odoo 8 Dependencies
* python-geoip		65		Odoo 8 Dependencies
* python-gevent		66		Odoo 8 Dependencies
* python-unicodecsv		67		Odoo 8 Dependencies
* Python-cups		69		Odoo 8 Dependencies
* python-geoip		70		Odoo 8 Dependencies
* python-gevent		71		Odoo 8 Dependencies
* python-unicodecsv		72		Odoo 8 Dependencies
* wkhtmltopdf	(version if than needed) HTML to PDF Library for Encapsulation	73	http://www.turnkeylinux.org/forum/general/20150402/installing-odoo-step-step-tkl	Odoo 8 Dependencies
* ghostscript		74		Odoo 8 Dependencies
* graphviz		75		Odoo 8 Dependencies
* libpq-dev	Header files and static library for compiling C programs to link with the libpq library in order to communicate with a PostgreSQL database backend.	76		Odoo 8 Dependencies
* ca-certificates		77		Odoo 8 Dependencies
* python-six		78		Odoo 8 Dependencies
* binutils		79		Odoo 8 Dependencies
* cpp		80		Odoo 8 Dependencies
* cpp-4.7		81		Odoo 8 Dependencies
* gcc-4.7		82		Odoo 8 Dependencies
* libgmp10		83		Odoo 8 Dependencies
* libgomp1		84		Odoo 8 Dependencies
* libitm1		85		Odoo 8 Dependencies
* libmpc2		86		Odoo 8 Dependencies
* libmpfr4		87		Odoo 8 Dependencies
* libquadmath0		88		Odoo 8 Dependencies
* 				
* python-feedparser 	universal Feed Parser for Python	12.5	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-ldap	LDAP interface module	3.9	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* python-libxslt1	Python bindings for XSLT transformation library	3.95	https://doc.odoo.com/install/linux/server/#installing-the-required-packages	Odoo 8 Dependencies
* xfonts-base	HTML to PDF Library for Encapsulation	74	http://www.turnkeylinux.org/forum/general/20150402/installing-odoo-step-step-tkl	Odoo 8 Dependencies
* wkhtmltox	HTML to PDF Library for Encapsulation	75	http://www.turnkeylinux.org/forum/general/20150402/installing-odoo-step-step-tkl	Odoo 8 Dependencies
