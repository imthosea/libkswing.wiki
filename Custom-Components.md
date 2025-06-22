## Custom Components

KSwing has some custom components not found in normal Swing. (Currently, there's 3)

### KCircleButton
A `JButton` with a circular clip. Normally when providing a circle-shaped icon to `JButton` you'll end up with a gray square drawn behind it; use this for a mostly-perfect circular button.
```kotlin
KCircleButton(icon = UIManager.getIcon("OptionPane.informationIcon")) {
	// ...
}
```

### KPlaceholderTextField / KPlaceholderTextArea
`JTextField` or `JTextArea` with placeholder text shown when the component is not focussed and has no inputted text.<br>
Use `onShowPlaceholder` and `onHidePlaceholder` to customize the component when the placeholder is shown or hidden.
```kotlin
KPlaceholderTextField(
	placeholderText = "Enter text here...",
) {
	onShowPlaceholder {
		kItalic = true
		foreground = Color.GRAY
	}
	onHidePlaceholder {
		kItalic = false
		foreground = Color.WHITE
	}
}
```