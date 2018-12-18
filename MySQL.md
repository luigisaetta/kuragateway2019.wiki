December 2018

I have added support for local storage of incoming messages inside a MySQL DB.
MySQL must be available on the Kura IoT Gateway and locally accessible.
Access it through Java MySQL Connector, whose jars are bundled inside the OSGi bundle.

Message are stored inside MESSAGES table in "kura" (this is the name!) DB.  