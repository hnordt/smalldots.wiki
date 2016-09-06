Probably when using `Fetch` you'll need to apply some defaults. You can do it with basic React composition:

```js
// src/Fetch.js

import React, { Component } from 'react'
import SmalldotsFetch from 'smalldots/lib/Fetch'

const UNAUTHORIZED = 401
const INTERNAL_SERVER_ERROR = 500

export default class Fetch extends Component {
  static propTypes = {
    ...SmalldotsFetch.propTypes,
    // SmalldotsFetch.propTypes.url is required by default
    // so we'll make it optional
    url: PropTypes.string,
    path: PropTypes.string
  }

  getUrl() {
    if (!this.props.url && !this.props.path) {
      throw new Error('Either url or path is required')
    }
    if (this.props.path) {
      return `${process.env.API_URL}/${this.props.path}`
    }
    return this.props.url
  }

  handleError = error => {
    if (error.status === UNAUTHORIZED) {
      // sendNotification and logout could be Redux actions
      sendNotification('danger', 'Session expired, please login again')
      logout()
    }
    if (error.status === INTERNAL_SERVER_ERROR) {
      const { method, url } = this.props
      Rollbar.error('Something bad happened', { method, url })
    }
    if (this.props.onError) {
      this.props.onError(error)
    }
  }

  render() {
    return (
      <SmalldotsFetch
        {...this.props}
        url={this.getUrl()}
        onError={this.handleError}
      />
    )
  }
}

// Now you can import Fetch from src/Fetch.js and use it :)
```