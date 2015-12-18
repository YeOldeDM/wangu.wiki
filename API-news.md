**func reset():**  
Clears all text from the newsbox.  
* _material_ 0=Metal, 1=Crystal, 2=Nanium, 3=Tech    
Returns: _n/a_  

***

**func message( _str_ text, _float_ time_code=-1):**  
Post a message to the newsbox. Accepts bbcode. Unix time can be passed to time_code to assign a time to the message.
* _text_ **string** text to post  
* _time_code_ **float** unix time, or -1 to assign no time-code     
Returns: _n/a_  