### Current use

#### Creating and submit a job

```ruby
# osc_machete_rails
jobs = []
solve_job = OSC::Machete::Job.new(script: staged_dir.join(Container::SOLVE_SCRIPT_NAME))
post_job = OSC::Machete::Job.new(script: staged_dir.join(Container::POST_SCRIPT_NAME))

post_job.afterany(solve_job)

jobs << solve_job
jobs << post_job

jobs.each(&submit)
jobs.each { |j| simulation_jobs.create(job: j) }
```

One originally was to encapsulate the algorithm that "an unsubmitted job" is one without a pbsid. However, in practice this is not used, as this logic is moved to osc_machete_rails.

```ruby
# Workflow#status

# depends on jobs_active_record_relation being defined
module StatusMethods
  delegate :not_submitted?, :submitted?, :completed?, :passed?, :failed?, :active?, to: :status

  # Reduce the jobs to a single OSC::Machete:Status value
  #
  # Assumes `jobs_active_record_relation` is a Statusable ActiveRecord
  # model. Get array of status values (one for each job) and then add them
  # together to get one value. OSC::Machete::Status#+ is overridden to 
  # return the highest precendent status value when adding two together.
  # @return [OSC::Machete::Status] a single value representing the status 
  def status
    statuses = jobs_active_record_relation.to_a.map(&:status)
    statuses.empty? ? OSC::Machete::Status.not_submitted : statuses.reduce(&:+)
  end
end
```

Therefore, the "state" of being "not submitted" for OSC::Machete::Job is not useful i.e.:

1. having `pbsid` modified internally after submitting a job
2. instantiating a OSC::Machete::Job instance without a `pbsid`

#### Persisting the job attributes to the database for future interactions with that job



#### Updating the status of a job

```ruby
# Statusable.update_Status_of_all_Active_jobs

```

* problems
  * when not eager loading classes, `Statusable.classes` is empty
  * osc_machete_rails called this in a before_action on the ApplicationController, injecting it via a Rails Engine - in certain cases the result is this method does not get called
* solution (**osc_machete_rails 2.0.0**)
  * add class method to update the status of all active jobs for that job type
  * have the developer call this method directly in the controller
  * update generator to add an explicit before_action call to update the status of these jobs on the controller
