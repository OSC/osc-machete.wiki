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

```ruby
# Build the results validation method name from script_name attr
# using ActiveSupport methods
#
# Call this using the Rails console to see what method you should implement
# to support results validation for that job.
#
# @return [String] A string representing a validation method name from script_name attr
# using ActiveSupport methods
def results_validation_method_name
  File.basename(script_name, ".*").underscore.parameterize('_') + "_results_valid?"
end

# A hook that can be overidden with custom code
# also looks for default validation methods for existing
# WARNING: THIS USES ActiveSupport::Inflector methods underscore and parameterize
#
# @return [Boolean] true if the results script is present
def results_valid?
  valid = true

  if self.respond_to?(:script_name) && !script_name.nil?
    if self.respond_to?(results_validation_method_name)
      valid = self.send(results_validation_method_name)
    end
  end

  valid
end

def update_status!(force: false)
  # this will make it easier to differentiate from current_status
  cached_status = status

  # by default only update if its an active job
  if  (cached_status.not_submitted? && pbsid) || cached_status.active? || force
    # get the current status from the system
    current_status = job.status

    # if job is done, lets re-validate
    if current_status.completed?
      current_status = results_valid? ? OSC::Machete::Status.passed : OSC::Machete::Status.failed
    end

    if (current_status != cached_status) || force
      self.status = current_status
      self.save
    end
  end

rescue PBS::Error => e
  # we log the error but we just don't update the status
  Rails.logger.error("During update_status! call on job with pbsid #{pbsid} and id #{id}" \
                      " a PBS::Error was thrown: #{e.message}")
end
```