#Welcome to the tli wiki!

## Setup development environment
### Step 1: Install rvm
We use RVM to manage our ruby versions (we build tli against ruby 2.x and 1.9.3), go to [https://rvm.io/](https://rvm.io/) and install it.

### Step 2: Install bundler
We use bundler to manage our dependencies, install it with:

    $ gem install bundler

### Step 3: Fork and clone the repo to your local machine
No comments :).

### Step 4: Install dependencies
Go to the project source code and run bundler to install the dependencies.

    $ cd /path/to/tli/
    $ bundler install

### Step 5: Run the tests
Before making any change make sure the tests are passing.

    $ bundle exec rake prepare_tests
    $ bundle exec rake test

The tests make requests to the real external services, if you run the tests very often (you should) then try creating a fake server and use Dnsmasq or other DNS server to redirect the external requests to the fake server.

Fortunately we already have that fake server, it's located at `suport/fake_api_server.rb`. However you should install Dnsmasq by yourself. Once Dnsmasq is installed we need some configurations:

Add the following to `/etc/dnsmasq.conf` to redirect any request to google to our local server:

    address=/translate.google.com/127.0.0.1

Restart Dnsmasq with `service dnsmasq restart`.

Add the following in the first line of `/etc/resolv.conf`:

    nameserver 127.0.0.1

Launch the fake server:

    $ cd /path/to/tli
    $ rvmsudo ruby support/fake_api_server.rb

Note the use of **rvmsudo**, not `sudo`.

The next time you run the tests all requests will be redirected the our local server, the tests will run faster, and we'll not waste our API rate limit (Google is an exception because we do not consume the API directly).


And that's it. Happy coding!
