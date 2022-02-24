### Description
The code that gave error was [**_emails.py_**](https://github.com/Rachelxcii/Automating-Real-World-Tasks-with-Python/blob/main/Qwiklab%20Week%204/emails.py).
<br/>
On line 18 you can see **_'with open(attachment, 'rb') as at:'_**, previously it was **_'with open(attachment) as at:'_**
<br/>
It is important to know: attachment = '/ < directory > /< file_name >.pdf
<br/>
<br/>
This is the error I obtained:
<br/>
<br/>
Traceback (most recent call last):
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
The error is caused because you have to convert the '< file_name >.pdf' to binary format.

### Solution
When 'with open()' is used in python, to use the 'rb' mode opens the file in binary format for reading.
In this part **_'with open(attachment) as at:'_**, you can use **_'rb'_**, and you obtain: **_'with open(attachment, 'rb') as at:'_**
This fixes the problem.


