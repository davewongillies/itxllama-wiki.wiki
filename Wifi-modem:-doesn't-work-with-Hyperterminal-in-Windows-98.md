# Problem

The built in [wifi modem](https://github.com/TheOldNet/vintage-computer-wifi-modem) as assigned to COM2 doesn't work with Hyperterminal or Dial-Up Networking

# Solution

In any settings (Control Panel, Hyperterminal, any communications program that you use under Windows 98) ensure that all flow control options as disabled, for example:

* Hardware (RTS/CTS)
* Software (XON/XOFF)

The flow control options can be found in Control Panel -> Modems, then in your modem's properties, goto Connection -> Advanced, uncheck `Use flow control`.