```
{
entitites: {
  users: {
    1: {
      id: 1,
      username: jay,
      tasksAuthored: [1],
      tasksAssign: [],
    }
    3: {
      id: 3,
      username: bill,			
      tasksAuthored: [],
      tasksAssign: [1],			
    }
  },
  tasks: {
    1: {
      id: 1,
      description: "mow lawn"
      userId: 1,
      taskerId: 3
    }
  }
  reviews: {
    4: {
      id: 4,
      body: "Excellent work",
      positive: true,
      authorId: 1,
      taskerId:3
    }
  }
}
		