
<%@ include file="/webui/commons/taglibs.jsp" %>

<%@ taglib uri="/my-core-rt" prefix="c"%>

web.xml
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://java.sun.com/xml/ns/javaee"
         xmlns:jsp="http://java.sun.com/xml/ns/javaee/jsp" xmlns:web="http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"
         xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"
         version="2.5">
    <jsp-config>
        <taglib>
            <taglib-uri>/my-core-rt</taglib-uri>
            <taglib-location>/WEB-INF/tld/my-core-1_0-rt.tld</taglib-location>
        </taglib>
    </jsp-config>
</web-app>

<taglib>
    <tag>
      <name>if</name>
      <tag-class>org.apache.taglibs.standard.tag.rt.core.IfTag</tag-class>
      <body-content>JSP</body-content>
      <description>Simple conditional tag, which evalutes its body if the
        supplied condition is true and optionally exposes a Boolean
        scripting variable representing the evaluation of this condition</description>
      <attribute>
       <name>test</name>
       <required>true</required>
       <rtexprvalue>true</rtexprvalue>
       <type>boolean</type>
      </attribute>
      <attribute>
       <name>var</name>
       <rtexprvalue>false</rtexprvalue>
      </attribute>
      <attribute>
       <name>scope</name>
       <rtexprvalue>false</rtexprvalue>
      </attribute>
     </tag>
</taglib>
