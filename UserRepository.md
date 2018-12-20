```ts

export default class UserRepository {

  public async saveUser(users: User[]): Promise<void> {
      // Create an instance of userDao
      const userDao = new UserDao()
      let created = 0
      let updated = 0
      users.map(async (el) => {
        const flag = (await userDao.getUserById(el.id)) === undefined ? true : false 
        if(flag) {
          // Save the user if it doesnt exist in database
          await userDao.addUser(el)
          created++
        } else {
          // Save the user if it doesnt exist in database
          await userDao.updateUser(el)
          updated++
        }
      })

      // When all users are saved we can update the statistics by calling the statisticService
      const statisticsService = new StatisticsService()
      await statisticsService.notifyUserCreated(created)
      await statisticsService.notifyUserUpdated(updated)
  }
}


```