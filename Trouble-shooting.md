# Symptoms of problem and known solution for it
##  After start first Web page is blank and Glassfish log contains following exception:
* java.net.UnknownHostException: {{ computer host name }} .... : unknown error
          at java.net.InetAddress.getLocalHost(InetAddress.java:1505)
          at com.sun.enterprise.util.net.NetUtils.getCanonicalHostName(NetUtils.java:300)
          ... ?? more
          Caused by: java.net.UnknownHostException: wolverine.a-d.cz: unknown error
	  at java.net.Inet6AddressImpl.lookupAllHostAddr(Native Method)
	  at java.net.InetAddress$2.lookupAllHostAddr(InetAddress.java:928)
	  at java.net.InetAddress.getAddressesFromNameService(InetAddress.java:1323)
	  at java.net.InetAddress.getLocalHost(InetAddress.java:1500)
	  ... 33 more
