All components should be functional components if they can be. I believe you can use React hooks. If not, we will be forced to switch to regular class components (which is totally fine).

Please follow the following structure to begin your app. Use the empty `<></>` when you can instead of `div`s because of the nesting structure. The empty `<></>` is a shorthand for `<React.Fragment>`. Please see [here](https://reactjs.org/docs/fragments.html) to learn about what React Fragments are.

I have not introduced any linting tools at this moment. I will introduce those later, maybe when we switch to TypeScript.

The `Constants` will have things like `primaryColor` and `fontFamily` in it. For now, don't worry too much about it. Later on we will use this file for our main themes.

```jsx
import React from 'react';
import Constants from '../../global_constants/Constants';

/**
 * @returns {React.Component}
 */
const SideBySideContent = () => {
    return <></>;
}

export default SideBySideContent;
```