# EX01 Developing a Simple Webserver

# Date:
# AIM:
To develop a simple webserver to serve html pages and display the configuration details of laptop.

# DESIGN STEPS:
## Step 1:
HTML content creation.

## Step 2:
Design of webserver workflow.

## Step 3:
Implementation using Python code.

## Step 4:
Serving the HTML pages.

## Step 5:
Testing the webserver.

# PROGRAM:
from http.server import HTTPServer, BaseHTTPRequestHandler

content = '''
<!DOCTYPE html>
<html>
<head>
    <title>Network Protocols</title>

    <style>
        body {
            font-family: Arial;
            background: linear-gradient(to right, #dceeff, #fce1f5);
            margin: 0;
            padding: 40px;
        }

        h1 {
            text-align: center;
            color: #7132d5;
            margin-bottom: 25px;
        }

        table {
            width: 95%;
            margin: auto;
            border-collapse: collapse;
            background-color: white;
            box-shadow: 0 5px 15px gray;
        }

        th {
            background-color: #7836e8;
            color: white;
            padding: 16px;
        }

        td {
            text-align: center;
            padding: 13px;
            border: 1px solid #ddd;
        }

        tr:nth-child(even) {
            background-color: #fff3fa;
        }

        tr:nth-child(odd) {
            background-color: #eeeaff;
        }
    </style>
</head>

<body>

    <h1> List of Network Protocols</h1>

    <table>
        <tr>
            <th>S.No</th>
            <th>Protocol</th>
            <th>Full Form</th>
            <th>Purpose</th>
        </tr>

        <tr>
            <td>1</td>
            <td>HTTP</td>
            <td>Hypertext Transfer Protocol</td>
            <td>Transfers web pages</td>
        </tr>

        <tr>
            <td>2</td>
            <td>HTTPS</td>
            <td>Hypertext Transfer Protocol Secure</td>
            <td>Secure web communication</td>
        </tr>

        <tr>
            <td>3</td>
            <td>FTP</td>
            <td>File Transfer Protocol</td>
            <td>Transfers files</td>
        </tr>

        <tr>
            <td>4</td>
            <td>TCP</td>
            <td>Transmission Control Protocol</td>
            <td>Reliable data transmission</td>
        </tr>

        <tr>
            <td>5</td>
            <td>IP</td>
            <td>Internet Protocol</td>
            <td>Routes data packets</td>
        </tr>

        <tr>
            <td>6</td>
            <td>DNS</td>
            <td>Domain Name System</td>
            <td>Finds IP addresses</td>
        </tr>

        <tr>
            <td>7</td>
            <td>SMTP</td>
            <td>Simple Mail Transfer Protocol</td>
            <td>Sends emails</td>
        </tr>

        <tr>
            <td>8</td>
            <td>SSH</td>
            <td>Secure Shell</td>
            <td>Secure remote access</td>
        </tr>
    </table>

</body>
</html>

'''


class MyServer(BaseHTTPRequestHandler):

    def do_GET(self):
        print("Get request received...")
        self.send_response(200)
        self.send_header("content-type", "text/html")
        self.end_headers()
        self.wfile.write(content.encode())


print("This is my webserver")

server_address = ('', 8000)

httpd = HTTPServer(server_address, MyServer)

httpd.serve_forever()
# OUTPUT:


<img width="1263" height="590" alt="image" src="https://github.com/user-attachments/assets/c745e1dc-73de-43b8-a38d-f458d931fe55" />
<img width="1273" height="677" alt="image" src="https://github.com/user-attachments/assets/b944787c-25bb-4e7c-b497-e6128c7642fd" />
# RESULT:
The program for implementing simple webserver is executed successfully.
