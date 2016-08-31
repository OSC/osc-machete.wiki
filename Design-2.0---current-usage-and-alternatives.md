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

https://github.com/OSC/osc_machete_rails/blob/9a1204aab82af4dd816bbbf675d17341e7299c15/lib/osc_machete_rails/statusable.rb#L99-L125


```ruby
# Setter that accepts an OSC::Machete::Job instance
#
# @param [Job] new_job The Job object to be assigned to the Statusable instance.
def job=(new_job)
  if self.has_attribute?(:job_cache)
    self.script = new_job.script_path.to_s
    self.pbsid = new_job.pbsid
    self.host = new_job.host if new_job.respond_to?(:host)
  else
    self.script_name = new_job.script_name
    self.job_path = new_job.path.to_s
    self.pbsid = new_job.pbsid
  end

  begin
    self.status = new_job.status
  rescue PBS::Error => e
    # a safe default
    self.status = OSC::Machete::Status.queued

    # log the error
    Rails.logger.error("After submitting the job with pbsid: #{pbsid}," \
                       " checking the status raised a PBS::Error: #{e.message}")
  end
end

# Returns associated OSC::Machete::Job instance
def job
  OSC::Machete::Job.new(job_cache.symbolize_keys)
end
```

* problems
  * script in the job was previously used to determine the job directory; currently, this is not used, because staged_dir is now stored on the Workflow object
  * `pbsid`, `host`, and `status` were minimally required for submitting and updating the status of a job; now we want `clusterid` and `jobid` alongside `status`; we might want other attrs too
* solution
  * ?

#### Updating the status of a job

```ruby
# Statusable.update_Status_of_all_Active_jobs
# iterates through each Statusable klass and calls klass.active.each(&:update_status!)
```

* problems
  * when not eager loading classes, `Statusable.classes` is empty
  * osc_machete_rails called this in a before_action on the ApplicationController, injecting it via a Rails Engine - in certain cases the result is this method does not get called
  * the status updating doesn't actually belong here - it makes a big assumption the only time that you are calling `job=` is when you are creating a new job - this was added because we wanted a helpful getter/setter
* solution
  * add class method to update the status of all active jobs for that job type
  * have the developer call this method directly in the controller
  * update generator to add an explicit before_action call to update the status of these jobs on the controller
  * the `job=` setter can be simplified, and we can move that logic where it makes more sense, if submitting a job returns a "Job" instance that only has information about it
  * add a status thats is submitted (but not queued or held) to the OSC::Machete::Status

#### Deleting a job

???



### Other osc_machete_rails difficulties

* TODO

#### Validating Results

* problem: the validation method is on the job; but we want the validation method on the workflow now, as all the job knowledge has moved to the workflow
  * well this is actually debatable; ideally each job has its own validation in a workflow, and then when all the jobs complete if some jobs failed and others succeeded you can show this to the user (solving succeeded, but post failed) - this is the case with Container Fill Sim and Structural Optimizer - but not with FanSim, which had a set of validations for each part of the solving and one for the post; regardless, all of the validations were run AFTER the simulation completed
  * also, in reality, jobs are just completed; they may have an exit status of something other than 0, but we don't know that unless we check pbsacct

We had two states:

* active states => queued, running, etc.
* completed states => passed, failed
  * passed means completed and validation succeeded
  * failed means completed and validation failed

Notice there is no state for **completed but not yet validated**.

See code: https://github.com/OSC/osc_machete_rails/blob/9a1204aab82af4dd816bbbf675d17341e7299c15/lib/osc_machete_rails/statusable.rb#L127-L197

