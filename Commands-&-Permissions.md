##Standard Commands
 - /uquest - Gives you the help for uquest and list aliases /quest or /q (/q doesn't allways work if you have plugins like Questioner)
 - /uquest give - Gives quester a random quest.
 - /uquest done - Completes quester's current quest if done.
 - /uquest update - Updates/Removes gather quest items.
 - /uquest info - Gives quester info on their current quest.
 - /uquest stats - Gives quester their current stats.
 - /uquest amount - Tells the quester the amount of loaded quests.
 - /uquest drop - Drops quest.
 - /uquest top # - Shows quester the top questers.

##Admin Commands
 - /reloadquests - Reloads the quests.yml file.
 - /reloadconfig - Reloads config.yml (Deosn't seam to be working, will look at it later.)
 - /uquest set # - Set your quest to the number provided. *Added for troubleshooting*

##Permissions
 - uQuest.* - Gives you all uQuest commands. *Admin commands too*
 - uQuest.CanQuest - gives you acces to the uquest command but only lets you do help.
  - uQuest.CanQuest.* - Gives you acces to all standard uQuest commands.
  - uQuest.CanQuest.give - /uquest give
  - uQuest.CanQuest.info - /uquest info
  - uQuest.CanQuest.stats - /uquest stats
  - uQuest.CanQuest.done - /uquest done
  - uQuest.CanQuest.update - /uquest update
  - uQuest.CanQuest.amount - /uquest amount
  - uQuest.CanQuest.CanDropQuest - /uquest drop
 - uQuest.admin - /uquest set,/reloadquests,/reloadconfig