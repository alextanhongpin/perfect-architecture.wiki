# Folder Organization

It's typical to group files based on their usage. E.g.:

```bash
-- service
    |--user.js
    |--device.js
    |--index.js
```

It's better to require all the files from the folder in the `index.js` file and export them:

```javascript
// service/index.js
import user from 'user.js'
import device from 'device.js'
export default {
    user,
    device
}
```

```javascript
// Good
import Service from './service/index.js'

Service.user.all()
Service.device.post()

// Bad
import userService from './service/user.js'
import deviceService from './service/device.js'

userService.all()
deviceService.all()
```
