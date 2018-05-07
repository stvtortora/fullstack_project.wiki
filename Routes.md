Frontend 

include '/' {Nav Bar} 
include '/taskform' {Form Menu} 
exact '/taskform/describe' {DescribeForm} 
exact 'taskform/taskers' {PickTasker} 
exact 'dashboard' {Dashboard} 

Backend 

api/categories 
api/locations 
api/ taskers 
api/timeslots 