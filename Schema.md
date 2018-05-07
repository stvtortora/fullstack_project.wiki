**User**
 
id 
username 
password_digest 
bio 

belongs_to 
  location 

has_many 
  tasks_given 
  optional

has_many 
  tasks_assigned  
  optional (for taskers)

belongs_to 
  category 
  optional(for taskers) 

has_many 
  authored reviews 
  optional 

has_many
  reviews 
  optional 

has_many 
  timeslots
  optional (for taskers) 

**Task** 
  
  status: pending/approved/denied 
  size
  vehicle requirements 
  has_one 
    category 
  has_one 
    location 
  has_one 
    assigner 
  has_one 
    tasker 
  has_one 
    time slot

**Review** 
  Body 
  rating (positive/negative) 
  belongs_to 
    author 
  belongs_to 
    tasker 


**Category ** 
  title 
  has_many 
    taskers 

    
**Location** 
  title 
  has_many 
    taskers  

**TimeSlot ** 
  date 
  time 
  status (filled/open)
  belongs_to 
    tasker 
  belongs_to 
    task 




