# Contributing to BillCalc

Thank you for your interest in contributing to BillCalc! 🎉

This document provides guidelines for contributing to this project.

---

## 🌟 How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues. When creating a bug report, include:

- **Clear title and description**
- **Steps to reproduce** the issue
- **Expected vs actual behavior**
- **Screenshots** if applicable
- **Browser and device** information

**Example:**
```markdown
**Title:** Calculator gives wrong result for subsidized bills

**Description:** When subsidy amount is greater than energy charges, 
calculator shows negative rate per unit.

**Steps to Reproduce:**
1. Enter Gross Energy: 1000
2. Enter Subsidy: 1500
3. Click Calculate

**Expected:** Show error or handle edge case
**Actual:** Shows -10.5 rate per unit

**Browser:** Chrome 120, Windows 11
```

### Suggesting Features

Feature requests are welcome! Please:

- Use a clear, descriptive title
- Provide detailed description of the feature
- Explain why this would be useful
- Include mockups/examples if applicable

### Code Contributions

#### Getting Started

1. **Fork the repository**
   ```bash
   # Click "Fork" on GitHub
   ```

2. **Clone your fork**
   ```bash
   git clone https://github.com/yourusername/billcalc.git
   cd billcalc
   ```

3. **Create a branch**
   ```bash
   git checkout -b feature/amazing-feature
   ```

4. **Make your changes**
   - Write clear, commented code
   - Follow existing code style
   - Test thoroughly

5. **Commit your changes**
   ```bash
   git add .
   git commit -m "Add amazing feature"
   ```

6. **Push to your fork**
   ```bash
   git push origin feature/amazing-feature
   ```

7. **Open a Pull Request**
   - Go to original repository on GitHub
   - Click "New Pull Request"
   - Select your branch
   - Describe your changes

---

## 📝 Code Style Guidelines

### HTML
- Use semantic HTML5 elements
- Proper indentation (2 spaces)
- Include ARIA labels for accessibility
- Comment complex sections

```html
<!-- Good -->
<section class="calculator" aria-label="Electricity Bill Calculator">
  <h2>Calculate Your Bill</h2>
  <form>
    <!-- Form content -->
  </form>
</section>

<!-- Bad -->
<div class="calculator">
  <div class="title">Calculate Your Bill</div>
<form>
<!-- ... -->
</form>
</div>
```

### CSS
- Use meaningful class names
- Group related styles
- Comment complex calculations
- Mobile-first approach

```css
/* Good */
.input-field {
  /* Base styles */
  width: 100%;
  padding: 1rem;
  
  /* Visual styles */
  background: rgba(15, 23, 42, 0.6);
  border: 2px solid rgba(148, 163, 184, 0.15);
  border-radius: 14px;
}

/* Avoid */
.if {
  width: 100%; padding: 1rem; background: rgba(15, 23, 42, 0.6);
}
```

### JavaScript
- Use ES6+ features
- Clear variable names
- Comment complex logic
- Handle errors gracefully

```javascript
// Good
function calculateElectricityBill(billData) {
  // Validate inputs
  if (!billData.totalUnits || billData.totalUnits <= 0) {
    throw new Error('Total units must be greater than 0');
  }
  
  // Calculate net energy
  const netEnergy = billData.grossEnergy - billData.subsidy;
  const ratePerUnit = netEnergy / billData.totalUnits;
  
  return {
    netEnergy,
    ratePerUnit,
    // ... other calculations
  };
}

// Avoid
function calc(d) {
  var x = d.g - d.s;
  return x / d.t;
}
```

---

## 🧪 Testing Guidelines

Before submitting a PR, test:

### Functionality
- [ ] Calculator produces accurate results
- [ ] PDF generation works
- [ ] All input validation works
- [ ] Error handling works properly

### Compatibility
- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Edge (latest)
- [ ] Mobile browsers (iOS Safari, Chrome Android)

### Responsiveness
- [ ] Desktop (1920px, 1366px, 1024px)
- [ ] Tablet (768px, 834px)
- [ ] Mobile (375px, 414px, 320px)

### Performance
- [ ] Page loads in < 2 seconds
- [ ] No console errors
- [ ] Smooth animations (60fps)

---

## 🔄 Pull Request Process

1. **Update documentation** if needed
2. **Add yourself** to contributors (if first contribution)
3. **Link related issue** if applicable
4. **Wait for review** - be patient!
5. **Address feedback** if requested
6. **Celebrate** when merged! 🎉

### PR Title Format
```
[Type] Brief description

Examples:
[Feature] Add support for multiple electricity boards
[Fix] Correct rate calculation for zero subsidy
[Docs] Update installation instructions
[Style] Improve mobile responsiveness
```

### PR Description Template
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Performance improvement
- [ ] Code refactoring

## Related Issue
Fixes #(issue number)

## Testing
- [ ] Tested on Chrome
- [ ] Tested on Firefox
- [ ] Tested on Safari
- [ ] Tested on mobile
- [ ] All existing tests pass

## Screenshots (if applicable)
Add screenshots here

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex code
- [ ] Documentation updated
- [ ] No new warnings generated
```

---

## 🎯 Areas for Contribution

### High Priority
- [ ] Add support for more Indian electricity boards
- [ ] Improve calculation accuracy
- [ ] Better mobile UX
- [ ] Accessibility improvements
- [ ] Translation to Hindi/other languages

### Medium Priority
- [ ] Historical bill tracking
- [ ] Email reminders for bill due dates
- [ ] Comparison with previous months
- [ ] Data visualization (charts/graphs)

### Nice to Have
- [ ] Dark mode toggle
- [ ] Offline support (PWA)
- [ ] Export to Excel
- [ ] Sharing functionality
- [ ] Print-optimized layouts

---

## 🚫 What NOT to Contribute

- Breaking changes without discussion
- Code that doesn't follow style guide
- Features that significantly increase complexity
- Dependencies that aren't absolutely necessary
- Code without proper testing

---

## 📜 Code of Conduct

### Our Standards

**Be respectful:**
- Use welcoming and inclusive language
- Respect differing viewpoints
- Accept constructive criticism gracefully
- Focus on what's best for the community

**Be collaborative:**
- Help others when you can
- Share knowledge and resources
- Give credit where due
- Be patient with newcomers

**Be professional:**
- Avoid personal attacks
- Don't harass or discriminate
- Respect privacy
- Follow project guidelines

### Enforcement

Violations may result in:
1. Warning
2. Temporary ban from contributing
3. Permanent ban

Report violations to: [your-email@example.com]

---

## 🏆 Recognition

Contributors will be:
- Listed in README.md
- Mentioned in release notes
- Given credit in commit messages

Top contributors may be invited to become maintainers.

---

## 📞 Questions?

- Open an issue with "Question" label
- Email: [your-email@example.com]
- Discuss in pull request comments

---

## 📚 Resources

- [How to Contribute to Open Source](https://opensource.guide/how-to-contribute/)
- [GitHub Flow Guide](https://guides.github.com/introduction/flow/)
- [Semantic Versioning](https://semver.org/)
- [Conventional Commits](https://www.conventionalcommits.org/)

---

## 🙏 Thank You!

Every contribution, no matter how small, makes BillCalc better for everyone. Thank you for taking the time to contribute!

**Happy coding! 💻✨**
