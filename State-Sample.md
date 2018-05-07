{

entities {
  task: { 
    id: 1,
    name: Task1,
    location: ny, 
    category: mounting, 
    taskerId: 4, 
    requesterId: 3
  }, 
  
  comments: {
    4 { 
      body: some text, 
      taskerId: 4, 
    }, 
  } 
  
  taskersindex: {
    3: {
      name: Steven, 
      bio: some text,
      tasks completed: 5      commentIds: [2,3,4], 
      
      //after clicking for more
      showDetails: true/false, 
      tasks completed: 5,  
      timeslotIds: [3,4,5,6]
    }, 
  }, 
  
  categories: {
    2: {
      name: Mounting
    },
  }, 
  
  locations: {
    7: {
      name: NewYork
    }
  }, 
  
  currentuser: {
   name: Bob, 
   taskIds: [3,4,5,6]
  }
}  

  ui: {

  } 

  errors: {
  } 
  
  session {
  id: 6
  }
}