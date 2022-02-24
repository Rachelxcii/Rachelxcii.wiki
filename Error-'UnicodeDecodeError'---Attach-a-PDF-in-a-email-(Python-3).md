### Description
<br/>
The code that gave error was [**_emails.py_**](https://github.com/Rachelxcii/Automating-Real-World-Tasks-with-Python/blob/main/Qwiklab%20Week%204/emails.py).
<br/>
On line 18 you can see **_'with open(attachment, 'rb') as at:'_**, previously it was **_'with open(attachment) as at:'_**
<br/>
<br/>
This is the error I obtained:
<br/>
<br/>
Traceback (most recent call last):
<p style="padding-left: 40px;">uhliuh</p>
  <br/>
  File "./report_email.py", line 59, in <module>
    main(sys.argv)
  <br/>
  File "./report_email.py", line 54, in main
    message = emails.generate_email(sender, receiver, subject, body, attachment)
  <br/>
  File "/home/student-04-405ced35d9bc/emails.py", line 18, in generate_email
    pdf = at.read()
  <br/>
  File "/usr/lib/python3.7/codecs.py", line 322, in decode
    (result, consumed) = self._buffer_decode(data, self.errors, final)
  <br/>
  UnicodeDecodeError: 'utf-8' codec can't decode byte 0x93 in position 10: invalid start byte


### What was it happening?
