This is package is designed to match the API of [async-selector-kit](https://www.npmjs.com/package/async-selector-kit) as closely as possible, but for react rather than redux.

# Installation

```
yarn add async-selector-hooks
```

# Example

```js
import React from 'react';
import { useAsyncSelector } from 'async-selector-hooks';
import { debounce } from 'lodash';
import api from './api';

export const SearchComponent = () => {
  const [searchText, setSearchText] = React.useState('');

  const [searchResults, loading] = useAsyncSelector({
    async: async (text) => {
      const results = await api.getResults(text);
      return results;
    },
    throttle: f => debounce(f, 300),
    defaultValue: [],
  }, [searchText])

  return <div>
    <input value={searchText} onChange={e => setSearchText(e.target.value)} />
    {
      loading
        ? <p>Loading...</p>
        : searchResults.map(str => <div>{str}</div>)
    }
  </div>
}

```
