**func set_storage( _int_ material ):**  
Set the resource's maximum storage capacity.  
* _material_ 0=Metal, 1=Crystal, 2=Nanium, 3=Tech    
Returns: _n/a_  

***

**func can_afford( _int_ material, _int_ value ):**  
Checks the bank to see if it has enough material to afford a value.  
* _material_ 0=Metal, 1=Crystal, 2=Nanium, 3=Tech  
* _value_ Amount of resource to check for    
Returns: **true** if current materials >= value, or **false**  

***

**func gain_resource( _int_ material, _int_ amount ):**  
Add an amount to one of the resources in the bank.  
* _material_ 0=Metal, 1=Crystal, 2=Nanium, 3=Tech  
* _amount_ Amount of resource to add to the bank    
Returns: _n/a_  

***

**func spend_resource( _int_ material, _int_ cost ):**  
Subtract an amount from one of the resources in the bank. Assumes the bank can afford this cost
* _material_ 0=Metal, 1=Crystal, 2=Nanium, 3=Tech  
* _cost_ Amount of resource to take from the bank    
Returns: _n/a_  

***

**func get_boost( _int_ material ):**  
Gets the total boost rate based on global boost levels.  
* _material_ 0=Metal, 1=Crystal, 2=Nanium, 3=Tech    
Returns **float** percentage boost for material

***

**func set_boost( _int_ material ):**  
Sets the global boost levels based on current structures that affect boost.  
* _material_ 0=Metal, 1=Crystal, 2=Nanium, 3=Tech    
Returns _n/a_  

***

**func get_workers( _int_ material ):**  
Get the current number of workers assigned to gather a resource.  
* _material_ 0=Metal, 1=Crystal, 2=Nanium, 3=Tech    
Returns **int** number of workers  

***

**func set_workers( _int_ material, _int_ amount ):**  
Set the current number of workers assigned to gather a resource.  
* _material_ 0=Metal, 1=Crystal, 2=Nanium, 3=Tech  
* _amount_ number of workers to assign   
Returns _n/a_  