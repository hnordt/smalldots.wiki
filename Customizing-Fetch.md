When using `Fetch` you'll need to set the base URL, and for some apps configure authorization and/or add custom error handling. You can do it with React composition:

```js
// src/Fetch.js

import React, { Component } from 'react'
import SmalldotsFetch from 'smalldots/lib/Fetch'

const UNAUTHORIZED = 401
const INTERNAL_SERVER_ERROR = 500

class Fetch extends Component {
  getUrl = () => process.env.REACT_APP_API_URL + this.props.url

  getHeaders = () => ({
    ...this.props.headers,
    Authorization: localStorage.token ? `Bearer ${localStorage.token}` : null
  })

  handleError = error => {
    if (error.status === UNAUTHORIZED) {
      // sendNotification and logout (you can use Redux actions if you want)
      sendNotification('danger', 'Session expired, please login again')
      logout()
    }
    if (error.status === INTERNAL_SERVER_ERROR) {
      const { method, url } = this.props
      Rollbar.error('Something bad happened', { method, url })
    }
    // As we've provided our own error handling method to onError
    // If we want to still support onError callback, we need to call it again
    if (this.props.onError) {
      this.props.onError(error)
    }
  }

  render() {
    return (
      <SmalldotsFetch
        {...this.props}
        url={this.getUrl()}
        headers={this.getHeaders()}
        onError={this.handleError}
      />
    )
  }
}
```