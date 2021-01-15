The **Kanban Project Management App** aims to help in project management of [Agile](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#agile) teams.
Right now the application can be used determine when you may expect a [Roadmap](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#roadmap) of work to be finished, using the [Throughput](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#throughput) metrics of your team and the expected amount of work you've identified. Through the use of [Monte Carlo Simulations](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#monte-carlo-simulation) the app runs though various possible scenarios your team may work on the [Roadmap](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#roadmap) and determines how long each of those scenarios take to complete the whole [Roadmap](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#roadmap). You can use this information to gauge if you are on schedule or determine if the work is worth the effort of doing in the first place!

# Getting started
Eager to get started with the application? Great! Let me tell you how you can get started as quickly as possible.

## Gathering throughput metrics
The Kanban Project Management App consumes [Throughput](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#throughput) data about your team, which is the number of [Work Items](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#work-item) completed on a given workday. You can use [User Stories](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#user-story) that are completed at the end of a day, stickynotes that have been put in the DONE column of you physical board on the wall or the digital cards that can finished per day in digital environments like JIRA or Trello.

Once you know the number of [Work Items](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#work-item) that get completed each day for a given time period (for example over the last 2 or 6 weeks), you can enter them into the [Throughput](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#throughput) table, 1 row for each day. So if you've collected data over a 2 week period, you should now have entered 10 numerical values.

Can't be bothered to type them in manually? Well, you can also import the data from a csv file. Just make sure the csv file uses ';' as delimiter and has the column "NumberOfCompletedWorkItems". And yes, you can basically just create a file that would look something like this:
```
NumberOfCompletedWorkItems
1
2
3
4
5
```
This will work just as fine too. Easy!

## Determine the workload of your roadmap
Next for you is to determine the workload and express that as the same kind of [Work Items](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#work-item) you used to calculate the [Throughput](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#throughput) for. Did you track [User Stories](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#user-story) for your [Throughput](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#throughput)? Then express your workload for the [Roadmap](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#roadmap) in the number of expected [User Stories](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#user-story) too. And if you used [Sub-Tasks](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#sub-task), number of story points, cards or cookies... you guessed it, express you workload in that unit of measure too. Go ahead, fill that number into the field named "Number of Work Items".

## Configuring and running the Monte Carlo simulations
Now determine how many simulations you'd like to run. Typically, the higher is better up to a certain point. But higher also means it'll take longer to finish. Not sure about what number makes sense? Crank that number to 10000 and see where that gets you.
Next is determining the maximum number of [Iterations](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#iteration), or basically the maximum number of working days you'd like to consider for each simulation. Ideally you only need this number to be as high as the longest time expectable, or perhaps you already know about a hard deadline that you can fill in instead.
Now hit that "Estimate number of working days till completion" button to start doing the simulations!

Wait till it's finished. The time it takes to run the simulations depend on the size of the workload, the number of simulations being run and the maximum number of simulated working days to be run per simulations. But don't fear, the results are typically in within a couple of seconds for 10000 simulations of 200 [Work Items](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#work-item) and a 100 working day limit on a decent laptop. You might not even have time to grab a cup of coffee!

## Interpreting the results
The result table has 2 columns:
* "Number of days till completion of 'Roadmap' in simulation", which expresses the number of working days needed in terms of lead-time until the [Roadmap](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#roadmap) was completed in a given simulation.
* "Is 'Roadmap' estimation indeterminate", which expresses if the simulation needed more than the [Iteration](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#iteration) limit to complete the work or not. Ideally, the value is 'False'. In case it's true, that signals that this particular simulation got in a scenario where the workload couldn't be completed within the given time-limit.

Now that you have this data, what can you do with it? Well, you can do some statistical analysis on it. Paste the data in your spreadsheet of choice and for example determine the 95-percentile. Is that within budget? Good signal. Or you could plot the data in a histogram to get an idea of the [Probability Density Function](https://github.com/Xilconic/Kanban_project_management/wiki/Terminology#probability-density-function) of when the work can be expected to be completed.