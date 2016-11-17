## Mounting the plugin
The following code snippet will mount the plugin on the `/paymob` namespace if added to your routes file.
```ruby
mount PaymobRails::Engine, at: '/paymob'
```

## Overview
All functionality is also provided as concerns that can be plugged into your custom classes and further customized.
Check [concerns page](Concerns Guide) for further details.
### Provided endpoints
* Transaction Processed callback
* Order Retrieval endpoint
* Delivery update callback


### Provided models
* APIKey model
* Order model
* Transaction model
* PaymentMethod model (gateway configurations)


### Provided helpers
* Payment Key creation
* IFrame embedding
* WebSocket key management


## Configurations