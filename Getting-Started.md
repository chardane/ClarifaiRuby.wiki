## Table of Contents
- [Prerequisites](#prerequisites)
  - [Clarifai Developer Account](#clarifai-developer-account)
  - [Ruby](#ruby)
    - [RVM (Optional)](#rvm-optional)
    - [Bundler](#bundler)
    - [Gem Dependencies](#gem-dependencies)
- [Installation](#installation)
- [Configuration](#configuration)

### Prerequisites

#### Clarifai Developer Account
Before you can utilize this gem, you will need to be sure to have a [developer account](https://developer.clarifai.com/signup/?code=champs).
Once you have a developer account, you will then need to select an [API Pricing plan](https://developer.clarifai.com/pricing/).
It truly depends on what you need, but the Free plan is sufficient if you are expecting your project to only be a demo rather than a product.
From there then you will need to [create a new Application](https://developer.clarifai.com/account/applications/new) by giving it a name,
selecting your default model (if you are unsure which one, select the latest version), and then you can select the language (default English).

From there you will have an application with a Client ID and Client Secret! This will be important to any usage of the Clarifai API.

If there is any issues with setting up an account or creating an application, go to [Clarifai's support page](https://developer.clarifai.com/support/).

#### Ruby
**ClarifaiRuby** is a **Ruby gem**. This means that in order for you to utilize
this API Wrapper, you are **required** to have the [Ruby Programming language](https://www.ruby-lang.org/en/)
installed on your system.

##### RVM (Optional)
While you are able to use the gem without some sort of Ruby manager, we recommend [RVM](http://rvm.io/).
This will reduce the potential past/present/future conflicts with any other projects as far as what version of
Ruby you are using along with handling the versions of gems that ClarifaiRuby is dependent on.

##### Bundler
Before you can install any dependencies for ClarifaiRuby, you need to make sure to have `bundler`.
Simply using `gem install bundler`.

##### Gem Dependencies
Currently, the **runtime dependencies** of ClarifaiRuby is reliant on
`multihttparty`( because of this, it is also reliant on `json` and `multi_xml`).


### Installation
You have two options to installing ClarifaiRuby:

**Option 1**:
Put this within your `Gemfile`:

```ruby
gem 'clarifai_ruby'
```

And then execute:
```
$ bundle
```

**Option 2**:
Install it for your own by:
```
$ gem install clarifai_ruby
```

### Configuration
**Pending**
