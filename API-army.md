**func new( _bool_ from_pool=true ):**  
Builds a new army using current stats derived from Equipment structures.  If from_pool is true, the amount of Troopers in the new army are subtracted from the current population.   
Returns: _n/a_  

***

**func attack( ):**  
Rolls a number between the army's minimum and maximum damage values.     
Returns: _int_ points of damage dealt 

***

**func take_damage( _int_ dmg ):**  
The army takes _dmg_ points of damage to its current HP. Kills the army if HP drops to or below zero.   
Returns: _n/a_  

***

**func set_total_health(  ):**  
Defines army's Armor rating, and sets army's total health.  
Returns: _n/a_  

**func get_total_health(  ):**  
Returns army's current total health based on number of troops and current Armor rating.  
Returns: _int_ total HP of the army  

***

**func set_equipment( _int_ equip ):**
Sets the equipment rating _equip_. 0=Weapons, 1=Armor, 2=Shields.  
Returns: _n/a_  

**func set_all_equipment( ):**
Sets the ratings of all equipment.  
Returns _n/a_  

**func set_weapons( ):**
Sets the rating for Weapons.  
Returns _n/a_  

**func set_armor( ):**
Sets the rating for Armor.  
Returns _n/a_  

**func set_shields( ):**
Sets the rating for Shields.  
Returns _n/a_  

***

**func set_armor(  ):**  
Sets all health-based equipment derived from Equipment Structures.  
Returns: _n/a_  

***

**func set_shields(  ):**  
Sets all shields-based equipment derived from Equipment Structures. 
Returns: _n/a_  

***

**func get_shields(  ):**  
Calculates the army's Shields value based on number of troopers and Shields-based Equipment Structures. 
Returns: _int_ total Shields value  

***

**func set_combat_ready( _bool_ ready  ):**  
Set the army's combat ready status.  Armies will only fight if their combat ready status is True.
Returns: _n/a_  

***

**func is_combat_ready(  ):**  
Returns the army's current combat ready status.
Returns: _bool_ True if the army is ready to fight, or False