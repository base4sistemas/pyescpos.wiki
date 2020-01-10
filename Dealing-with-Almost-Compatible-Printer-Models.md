Supose you are dealing with a printer model that is 95% compatible with an already existing implementation provided by PyESCPOS, say, Epson TM-T20, but the centering justification is not working.

Than, you check the manuals for your model and realize that the set center justification command is a sequence of two bytes `"x1B 0x71"`, but the implementation for Epson TM-T20 is issuing three bytes `"0x1B 0x6A 0x01"`.

You can create a simple Python class extending the model that seems to be the most compatible one, and override only the method that is causing trouble:

```python
from escpos.impl import epson

class MyModel(epson.TMT20):
    def justify_center(self):
        self.device.write(b'\x1B\x71')
```

And you're done! All methods related to centering text should now be working as expected.