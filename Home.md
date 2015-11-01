![](https://raw.githubusercontent.com/ugli/jocote/gh-pages/images/logo.png)
# Welcome to the jocote wiki!

`
import static org.hamcrest.CoreMatchers.*;
import static org.junit.Assert.*;

import se.ugli.jocote.*;
import se.ugli.jocote.activemq.ActiveMqDriver;

DriverManager.register(new ActiveMqDriver());
Connection connection = DriverManager.getConnection(url);
connection.put("hej");
String message = connection.get();
assertThat(message, equalTo("hej"));

`

