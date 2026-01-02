# DelphiOpenAI

[Demo](http://tamerayd.in/DelphiOpenAI/)

## Usage

Install **DelphiOpenAI** via [Bower](http://bower.io):
```bash
bower install DelphiOpenAI --production
```

Include main files:
```html
<link rel="stylesheet" href="bower_components/DelphiOpenAI/dist/DelphiOpenAI.min.css">
<script src="bower_components/DelphiOpenAI/dist/DelphiOpenAI.min.js"></script>
```

Include ``angularInlineEdit`` module as a dependency into your app:
```javascript
angular
  .module('yourApp', [
    'angularInlineEdit'
  ]);
```

Pass your model to ``inline-edit`` attribute on your HTML element and provide a callback function to listen changes:
```html
<span inline-edit="yourModel"></span>
<!-- with optional attributes:
  inline-edit-callback="yourListener(newValue)"
  inline-edit-validation="yourValidator(enteredValue)"
  inline-edit-placeholder="Type a value..."
  inline-edit-btn-edit="Click to edit"
  inline-edit-btn-save="Save me"
  inline-edit-btn-cancel="Nevermind"
  inline-edit-on-blur="cancel" // 'cancel' or 'save'
  inline-edit-on-click
  inline-edit-textarea // uses <textarea> instead <input> & disables Enter key submit
-->
```

## Development

See the instructions at [ng-pack](https://github.com/tameraydin/ng-pack#usage).

## License

MIT [http://tameraydin.mit-license.org/](http://tameraydin.mit-license.org/)
