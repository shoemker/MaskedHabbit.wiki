```
{
entitites: {
  users: {
    1: {
      id: 1,
      username: jay,
      tasks_authored: [1],
      tasks_assign: [],
    }
    3: {
      id: 3,
      username: bill,			
      tasks_authored: [],
      tasks_assign: [1],			
    }
  },
  tasks: {
    1: {
      id: 1,
      description: "mow lawn"
      user_id: 1,
      tasker_id: 3
    }
  }
  reviews: {
    4: {
      id: 4,
      body: "Excellent work",
      positive: true,
      author_id: 1,
      tasker_id:3
    }
  }
}
		