# Welcome to the wxPython wiki!

Como instalar:
pip install -U -f https://extras.wxpython.org/wxPython4/extras/linux/gtk3/ubuntu-22.04 wxPython
sudo apt-get install libsdl2-mixer-2.0-0 libsdl2-image-2.0-0 libsdl2-2.0-0

import wx
app = wx.App()
frame = wx.Frame(None, title='Hello World')
frame.Show()
app.MainLoop()


