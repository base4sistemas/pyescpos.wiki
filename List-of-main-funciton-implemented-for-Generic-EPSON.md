# List of main functions implemented for Generic EPSON

**init(self)**:
   - self.device.write('\x1B\x40')


**lf(self, lines=1)**
   - Line feed. Issues a line feed to printer *n*-times.
     
**textout(self, text)**:
   - Write text "as-is".
      
**text(self, text)**:
   - Write text followed by a line feed.
      
**text_center(self, text)**:
   - Shortcut method for print centered text.
    
**justify_center(self)**:
   - Set justify to _center_

**justify_left(self)**:
   - Set justify to _left_

**justify_right(self)**:
   - Set justify to _right_    

**set_text_size(self, width, height)**:
   - Sets the font size to the integer width and height

# Other functions

    **set_expanded(self, flag)**
        param = '\x20' if flag else '\x00'
        self.device.write('\x1B\x21')


    set_condensed(self, flag):
        param = '\x0F' if flag else '\x12' # SI (on), DC2 (off)
        self.device.write('\x1B' + param)


    set_emphasized(self, flag):
        param = '\x01' if flag else '\x00'
        self.device.write('\x1B\x45' + param)


    ean8(self, data, **kwargs):
        """Render given ``data`` as **JAN-8/EAN-8** barcode symbology."""

    ean13(self, data, **kwargs):
        """Render given ``data`` as **JAN-13/EAN-13** barcode symbology."""

    code128(self, data, **kwargs):
        """Renders given ``data`` as **Code 128** barcode symbology.
        :param str codeset: Optional. Keyword argument for the subtype (code
            set) to render. Defaults to :attr:`escpos.barcode.CODE128_A`.
        .. warning::
            You should draw up your data according to the subtype (code set).
            The default is **Code 128 A** and there is no way (yet) to mix code
            sets in a single barcode rendering (at least not uniformly).
            Implementations may simply ignore the code set.
        """
    def qrcode(self, data, **kwargs):
        """
        Render given ``data`` as `QRCode <http://www.qrcode.com/en/>`_.
        """
    def _qrcode_impl(self, data, **kwargs):
        num_bytes = 3 + len(data) # number of bytes after `pH`
        # compute HI,LO bytes for the number of bytes (parameters) after `pH`;
        # this is possibly the safest way, but alternatives are:
        #
        #     size_H = num_bytes // 256 # (!) integer division (rounding down)
        #     size_L = num_bytes % 256
        #
        # or:
        #
        #     size_H, size_L = divmod(num_bytes, 256)
        #


    def cut(self, partial=True):
        """
        Trigger cutter to perform partial (default) or full paper cut.
        """

    def kick_drawer(self, port=0, **kwargs):
