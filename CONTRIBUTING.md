# Contributing to AI Mind Challenge

Thank you for your interest in contributing to AI Mind Challenge! 🎉

## How to Contribute

### Reporting Bugs

If you find a bug, please open an issue with:
- A clear title and description
- Steps to reproduce the bug
- Expected vs actual behavior
- Browser and OS information
- Screenshots if applicable

### Suggesting Features

We love new ideas! Open an issue with:
- Clear description of the feature
- Why it would be useful
- How it might work

### Adding New Levels

Want to add more levels? Great! Here's how:

1. Open `index.html`
2. Find the `levels` array in the JavaScript section
3. Add your level following this format:

```javascript
{
    type: 'pattern', // or 'sort', 'memory', 'grid', etc.
    desc: 'Your challenge description',
    answer: 'correct answer',
    options: ['option1', 'option2', 'option3'],
    hint: 'Helpful hint for players'
}
```

### Code Style

- Use clear, descriptive variable names
- Add comments for complex logic
- Keep functions small and focused
- Test your changes in multiple browsers

### Pull Request Process

1. Fork the repository
2. Create a new branch (`git checkout -b feature/YourFeature`)
3. Make your changes
4. Test thoroughly
5. Commit with clear messages (`git commit -m 'Add new memory level'`)
6. Push to your fork (`git push origin feature/YourFeature`)
7. Open a Pull Request

### Testing Checklist

Before submitting a PR, please verify:
- [ ] Game loads without errors
- [ ] All levels are playable
- [ ] Timer works correctly
- [ ] Drag and drop functions properly
- [ ] Sound effects play
- [ ] Responsive on mobile
- [ ] No console errors

## Code of Conduct

- Be respectful and inclusive
- Provide constructive feedback
- Help others learn and grow
- Have fun! 🎮

## Questions?

Feel free to open an issue for any questions!

Thank you for contributing! 🌟
