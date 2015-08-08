Exceptions, timeouts, environment ... all taken care of, just add your code :)

```Ruby
class BaseJob
  def _perform(args, environment)
    restore_environment(environment) do
      ActiveRecord::Base.connection_pool.with_connection do
        Timeout.timeout(30) do
          super(*args)
        end
      end
    end
  rescue Exception
    # not using sucker-punch built in handler to know the arguments when something fails
    Rollbar.error($!, [self.class.name, args, environment].inspect)
    raise
  end

  def self.enqueue(*args)
    args << capture_environment
    new.async._perform(*args)
  end

  private

  def self.capture_environment
    {
      tagged: Rails.logger.formatter.current_tags.dup,
      locale: I18n.locale
    }
  end

  def restore_environment(environment, &block)
    I18n.with_locale(environment.fetch(:locale)) do
      Rails.logger.tagged(*environment.fetch(:tagged), &block)
    end
  end
end

class MyJob < BaseJob
  include SuckerPunch::Job
  workers 2
  
  def perform(foo, bar)
    ... your code ...
  end
end

MyJob.enqueue('foo', 'bar')
```