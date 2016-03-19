<h1>Sending aditional info to server, and getting customised info from it</h1>
<h2>Sending parameters to the servlet</h2>
Gwtupload allows different mechanisms to send info when uploading a file:

1. Adding <strong>parameters</strong> to the query-string. It is the simplier way

    * <strong>Client</strong>
    ```java
    MultiUploader u = new MultiUploader();
    u.setServletPath(u.getServletPath() + "?myinfo=whatever");
    ```
    * <strong>Server</strong>
    ```java
    String myInfo = request.getParameter("myinfo");
    ```

2. Adding <strong>widgets</strong> to the FormPanel. It works with either single or multiple uploaders, and you can set the order in the formpanel. Note: to use PHP-APC you have to add hidden fields in the first position.
    * <strong>Client</strong>
    ```java
    SingleUploader u = new SingleUploader();
    u.add(new Hidden("myinfo", "whatever"), 0);
    ```
    * <strong>Server</strong>
    ```java
    for (FileItem item : getSessionFileItems(request)) {
      if (item.isFormField() &amp;&amp; "myinfo".equals(item.getFieldName())) {
        String myInfo = item.getString();
      }
    }
    ```

3. Changing the prefix of the input file name, you can not use spaces though.
    * <strong>Client</strong>
   ```java
   SingleUploader u = new SingleUploader();
   u.setFileInputPrefix("Whatever-"); 
   ```
    * <strong>Server</strong>
    ```java
    for (FileItem item : getSessionFileItems(request)) {
      if (!item.isFormField()) {
        String myInfo = item.getFieldName().split("-")[0];
      }
    }
    ```

<h2>Getting additional server information</h2>
<p><strong>Note</strong>: This information is for gwtupload 0.6.3, in older versions you have to deal with getServerResponse.</p>
<p>When a file is uploaded, gwtupload servlet returns a message which is parsed in client side being available as a java object.</p>
<p>The info not only includes important info only available at server side (size, content-type, etc), but a customized message which you can't send if you are extending UploadAction.</p>
The message can be in any format (text, xml, json).

* <strong>Server</strong>
    ```java
    	public class MyServlet extends UploadAction {
		public String executeAction(HttpServletRequest request, List sessionFiles) throws UploadActionException {
			String ret = "";
			for (FileItem item : getSessionItems(request)) {
				if (!item.isFormField()) {
					// Do anything with the file.
					// Update the string to return;
					ret += "server message";
				}
			}
			super.removeSessionFileItems(request);
			return ret;
		}
	}
    ```

* <strong>Client</strong>

    ```java
    	MultiUploader u = new MultiUploader();
	    u.addOnFinishUploadHandler(new OnFinishUploaderHandler() {
		public void onFinish(IUploader uploader) {
			if (uploader.getStatus() == Status.SUCCESS) {
				UploadedInfo info = uploader.getServerInfo();
				System.out.println("File name " + info.name);
				System.out.println("File content-type " + info.ctype);
				System.out.println("File size " + info.size);</p>
		
				// Here is the string returned in your servlet
				System.out.println("Server message " + info.message);
			}
		}    
	});
    ```

<h2>Server Configuration (troubleshooting)</h1>

<p>A high number of reported errors are related with the server configuration.
  * Verify that the <code>servlet-class</code> tag matches your servlet class.
  * Be sure that your customized servlet is in your classpath and extends <a href="http://gwtupload.googlecode.com/svn/site/apidocs/core/gwtupload/server/UploadAction.html">UploadAction</a>
  * The url-pattern should be accessible. I hereby recommend that you use wild-cards, just the configuration listed below works out-of-the-box.</p>

<p>If you are using GAE, please be aware that you will have many problems, so read the specific wiki page for it (not written yet).</p>

<strong>web.xml</strong>:
	```
	uploadServlet
	my.package.MyServlet
	
	uploadServlet
	*.gupld
	
	maxSize
	3145728
	
	slowUploads
	200
	
	noDataTimeout
	20000
	```
<h1>Questions</h1>

<p>Send emails to the group <a href="http://groups.google.com/group/gwtupload">gwtupload@googlegroups.com</a> to ask for help.</p>

<p>The group is public and it is indexed, so anyone should find and read your questions/answers.</p>

<p><strong>IMPORTANT!</strong> Comments in this page will be ignored, please use the mailing list.</p>

<p>Thank you.</p>

<hr>

<p><em>©2011 <a href="http://manolocarrasco.blogspot.com">Manuel Carrasco Moñino</a></em></p>