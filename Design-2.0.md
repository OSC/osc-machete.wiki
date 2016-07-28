Requirements and goals for redesign:

- no PBS directives in files
- developer would parameterize script and pull out PBS directives out of file and put it into the model which submits it
- generic machete job object not have submission arguments stored with it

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

  def initalize(cluster, id)
  end
end
```
