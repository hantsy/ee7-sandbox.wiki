#JSF 2.2: HTML5 Support#


No doubt HTML 5 is the hottest topic in web application development.

Besides adding a series of new elements, HTML 5 improves the form element support, the *type* attribute of *input* element can be *text*, *email*, *number*, *range*, *url*, *date* etc. Ideally, browser could provide native validation for these input elements.(but this feature support is very different between browsers).

#JSF 2.0

But in JSF 2.0, HTML 5 form element feature can not be rendered corrrectly in the standard JSF input components. For example, *&lt;input type="email"* can not be rendered by *&lt;h:inputText type="email"*. 

[omnifaces](https://code.google.com/p/omnifaces/) fixes the issues, and it adds basic HTML5 form elements support by a extened  *Html5RenderKitFactory*. 

Declares *Html5RenderKitFactory* in the faces-config.xml.

<pre>
&lt;factory>
	&lt;render-kit-factory>org.omnifaces.renderkit.Html5RenderKitFactory&lt;/render-kit-factory>
&lt;/factory>
</pre>

Now, the  *&lt;h:inputText type="email"* can be rendered as expected. 

But unfortunately, the omnifaces solution does not support custom *data-* attributes in the form input elements.

## HTML5 support in JSF 2.2

In Java EE 7, HTML 5 is the first class citizen. But refactoring all JSF components to add extra input attributes is not a smart decision. JSF 2.2 provided a compromise solution to support HTML 5.

You can add extra attributes to existed JSF input components by *Passthrough Attributes*.

And you can also use the plain HTML element as *Passthrough Elements* and add JSF specific attributes in the plain HTML elements.

###Passthrough Attributes

JSF 2.2 provides a new facelets taglib namespace for *Passthrough Attributes*.

<pre>
xmlns:p="http://xmlns.jcp.org/jsf/passthrough"
</pre>

For example, you want to add *placeholder* to input element, just added a *p:placeholder* attribute.

<pre>
&lt;h:inputText p:placeholder="Type text here..."/>
</pre>

This tell JSF HTMLRenderKit keep back the attribute *placeholder* directly, not like JSF 2.0, any none support attributes will be ate by HTML RenderKit.

The *core* taglib also added a new tag to support *passthrough* feature.

<pre>
&lt;f:passThroughAttribute name="placeholder" value="Type text here..."/>
</pre>

This is equivalent to the above version.

You can add more than one attributes at the same time.

<pre>
 &lt;h:inputText id="number" p:type="number" p:min="1" p:max="10"  value="..."/>
</pre>

Or use multi *f:passThroughAttribute* nested in the *inputText* component.

<pre>
&lt;h:inputText id="text" value="#{html5Bean.text}" required="true">  
    &lt;f:passThroughAttribute name="placeholder" value="Type text here..."/>
    &lt;f:passThroughAttribute name="required" value="true"/>
&lt;/h:inputText>
</pre>

Or use a *f:passThroughAttributes* nested in the *inputText* component, it can accept a *Map*.

<pre>
&lt;f:passThroughAttributes value="#{html5Bean.attrs}"/>
</pre>

In backend bean, a Map is declared.

<pre>
private Map&lt;String, String> attrs = new HashMap&lt;String, String>();

@PostConstruct
public void init() {
	log.info(" call init@");
	this.attrs.put("type", "range");
	this.attrs.put("min", "1");
	this.attrs.put("max", "10");
	this.attrs.put("step", "2");
}
</pre>

You can also use a  EL 3.0 Map expression as value. EL 3.0 is extracted from JSF specifcation as a standalone specification now, we will discuss it in further post.

<pre>
&lt;f:passThroughAttributes value="#{{'type':'range', 'min':'0', 'max':'10', 'step':'2'}}"/>
</pre>

A complete example of *Passthrough Attributes*.

<pre>
&lt;h:form>
	&lt;h:messages showDetail="false" showSummary="true"/>
	Text: &lt;h:inputText id="text" value="#{html5Bean.text}" required="true">  
	    &lt;f:passThroughAttribute name="placeholder" value="Type text here..."/>
	    &lt;f:passThroughAttribute name="required" value="true"/>
	&lt;/h:inputText>
	&lt;br/>
	Url: &lt;h:inputText id="url" value="#{html5Bean.url}">
	    &lt;f:passThroughAttribute name="type" value="url"/>
	&lt;/h:inputText>&lt;br/>
	Email: &lt;h:inputText id="email" p:type="email" value="#{html5Bean.email}" />&lt;br/>
	Number: &lt;h:inputText id="number" p:type="number" p:min="1" p:max="10"  value="#{html5Bean.number}" >
	    &lt;f:convertNumber minFractionDigits="0"/>
	&lt;/h:inputText> &lt;br/>
	Range: &lt;h:inputText id="range" value="#{html5Bean.range}">
	    &lt;!-- f:passThroughAttributes value="#{html5Bean.attrs}"/ -->
	    &lt;f:passThroughAttributes value="#{{'type':'range', 'min':'0', 'max':'10', 'step':'2'}}"/>
	    &lt;f:convertNumber minFractionDigits="0"/>
	&lt;/h:inputText>&lt;br/>
	Date: &lt;h:inputText id="date" p:type="date" value="#{html5Bean.date}" >
	    &lt;f:convertDateTime pattern="yyyy-MM-dd"/>
	&lt;/h:inputText>&lt;br/>
	&lt;h:commandButton value="Save" action="#{html5Bean.submit()}">
	    &lt;f:ajax execute="@form" render="@all"/>
	&lt;/h:commandButton>
&lt;/h:form>

&lt;h:panelGroup id="out">
	Text:  &lt;h:outputText value="#{html5Bean.text}"/>&lt;br/>
	Url:  &lt;h:outputText value="#{html5Bean.url}"/>&lt;br/>
	Email:  &lt;h:outputText value="#{html5Bean.email}"/>&lt;br/>
	Number:  &lt;h:outputText value="#{html5Bean.number}"/>&lt;br/>
	Range:  &lt;h:outputText value="#{html5Bean.range}"/>&lt;br/>
	Date:  &lt;h:outputText value="#{html5Bean.date}"/>&lt;br/>
&lt;/h:panelGroup>
</pre>

Through the *passthrough* feature in JSF 2.2, you can add any custom attribute to input element, such as the *data-XXX* attribute in Bootstrap framework.  

###Passthrough Elements

JSF 2.2 provides another facelets taglib namespace to support *Passthrough Elemnets*.

<pre>
xmlns:jsf="http://xmlns.jcp.org/jsf"
</pre> 

All plain HTML element will be converted to equivalent facelets components.

For example.

<pre>
&lt;input jsf:id="text" type="text" jsf:value="#{html5Bean.text}" required="required" placeholder="Type text here..."/>
</pre>

is equivalent to the *&lt;h:inputText*. All standard attributes of *h:inputText* can be converted automatically. The extra *placeholder* attributes will be keep as it is. 

You can find the complete comparison table between plain HTML and facelets taglib from [Oracle Java EE tutorial](http://docs.oracle.com/javaee/7/tutorial/doc/jsf-facelets009.htm).

As described in the Java EE tutorial, you have to mark at least one attribute with *jsf* prefix if you want the input element is processed as JSF components.

*NOTE: I found I have to add "jsf:" to the value attribute to make it work, or it will throw an exception at runtime. *

It is simple and stupid, and friendly to the web designer.

An complete example of the *Passthrough Elements*.

<pre>
&lt;h:form prependId="false">
	&lt;h:messages showDetail="false" showSummary="true"/>
	Text: &lt;input jsf:id="text" type="text" jsf:value="#{html5Bean.text}" required="required" placeholder="Type text here..."/>  
	&lt;br/>
	Url: &lt;input jsf:id="url" type="url"  jsf:value="#{html5Bean.url}"/>&lt;br/>

	Email: &lt;input type="email" jsf:id="email" jsf:value="#{html5Bean.email}" />&lt;br/>
	Number: &lt;input jsf:id="number" type="number" min="1" max="10"  jsf:value="#{html5Bean.number}" >
		&lt;f:convertNumber minFractionDigits="0"/>
	&lt;/input> &lt;br/>
	Range: &lt;input jsf:id="range"  type="range" min="1" max="10"  jsf:value="#{html5Bean.range}">
		&lt;f:convertNumber minFractionDigits="0"/>
	&lt;/input>&lt;br/>

	Date: &lt;input jsf:id="date" type="date" jsf:value="#{html5Bean.date}" >
		&lt;f:convertDateTime pattern="yyyy-MM-dd"/>
	&lt;/input>&lt;br/>
	&lt;input type="submit" jsf:id="submit" value="Save" jsf:action="#{html5Bean.submit()}">            
	&lt;/input>
&lt;/h:form>
</pre>


##The pain of HTML 5 support in browsers

Currently only [Opera](http://www.opera.com) supports all elements in this post.

The following is the result of HTML 5 *required* attribute validation. 

![the required true displayed in opera](https://github.com/hantsy/ee7-sandbox/wiki/jsf-html5-required-opera.png)

This is the the whole form displayed in Opera.

![the required true displayed in opera](https://github.com/hantsy/ee7-sandbox/wiki/jsf-html5-opera.png)

In Firefox, the *range*, *number*, *date* are not rendered as expected, they are displayed as plain text input instead.

HTML 5 is beautiful, but the browser support is not good as expected.


##Sample codes

Check out the complete codes from my github.com, and play it yourself.

[https://github.com/hantsy/ee7-sandbox](https://github.com/hantsy/ee7-sandbox)
