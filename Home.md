# Ume – Property-Based Testing Framework for Pharo

Welcome to the documentation for **Ume**, a property-based testing framework for the Pharo Smalltalk environment.

This wiki covers:
- Getting Started
- Property-Based Testing Concepts
- Basic usages
- Schema definition
- Generators
- API reference
- Examples
- Feedback-guided exploration
- Performance metrics
- Roadmap
- Contributing

---

## 🚀 Quick Start

```smalltalk
Metacello new
    baseline: 'Ume';
    repository: 'github://FedeLoch/Ume:main';
    onConflictUseIncoming;
    load.

UmeRunner test: SmallInteger >> #+ from: schema
```

See [[Getting Started]] for a complete introduction.