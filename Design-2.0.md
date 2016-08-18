Two options:

1. update osc-machete with new features
2. create new ood_batch gem with new features

### Immediate requirements for osc-vnc & vncsim:

- osc-vnc uses batch-connect that creates a script to submit to cluster, but it doesn't have submission arguments so osc-vnc needs to pass torque options (arguments) to the call to submit
- ood_cluster cluster object and batch script - give it to machete and have it sort it out (whether its machete rails or the machete job object)
- ~~there is a **new pbs** - machete needs to be updated to use new pbs - needs a host and an installation path to torque; the osc_cluster cluster object can provide these - vncsim needs to use latest pbs!~~ see osc-machete 2.0.0-pre1
- default host in machete?

Immediate solution:

https://github.com/OSC/osc-machete/issues/109 Allow passing adapter specific arguments in when submitting job 

```ruby
class OSC::Machete::Job

  def submit(options = {})
    ...

    @id = @adapter.submit(script_name, {
      depends_on: dependency_ids,
      host: @host,
      account_string: account_string,
      options: options
    }) 
  end
```

+

Update `TorqueHelper` class to use the latest version of the pbs gem.


***

### Long term requirements and goals for redesign:

- handle File as a valid submission
- require host as argument?
- osc specifics removed?
- no PBS directives in files
- developer would parameterize script and pull out PBS directives out of file and put it into the model which submits it
- generic machete job object not have submission arguments stored with it

- **use case: get a list of all job objects, with torque specific attrs like jobName so that you can filter the list of jobs based on jobName**

We have ood_cluster & ood_support, which osc-machete can now use.

Job object:

* OodCluster::Cluster cluster
* String id


Creating job objects with scripts but no job ids or creating job objects with job ids but no scripts

Suggestion: remove script out of Job

```ruby
class Job
  attr_reader :id, :cluster

  # return Job.new()
  def self.submit(script, cluster, options)
  end

  # array of Job objects - if array of ids is provided, return one Job instance for each
  # the adapter can decide whether to qstat all jobs and filter, or qstat multiple times
  def self.all(cluster, ids: [])
  end

  def initalize(cluster, id)
  end

  def status
  end
  def delete
  end
  def hold
  end
  def release
  end
end
```

Debate on optional `ids` argument to `Job.all`:

```ruby
Job.new(cluster, id)
Job.all(cluster)

# maybe
Job.all(cluster, ids: ['12','34','55'])

# or filter yourself
Job.all(cluster).select {}
['12','34','55'].map { Job.new(cluster, id) }
```

Should the Job object be immutable?

* would simplify job object
* would require moving everything dealing with submission out of Job object to a Script object and maybe a Submitter object to handle dependencies and properties of the job

