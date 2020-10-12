## About
* A micro web framework
* written in [[Python]]
### Usage
* Include Pinterest and LinkedIn

### Example
```
from flask import Flask
app = Flask(__name__)


@app.route('/')
def hello_world():
    return 'Hello, World!'

if __name__ == '__main__':
    app.run()
```
## See also
* [[Python]]