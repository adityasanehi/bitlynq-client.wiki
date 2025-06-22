Welcome to BitLynq! We appreciate your interest in contributing to this open-source torrent client. This guide will help you get started with contributing code, documentation, testing, and more.

## 🎯 Ways to Contribute

### Code Contributions
- **Bug fixes** - Help squash those pesky bugs
- **New features** - Implement requested or innovative features
- **Performance improvements** - Optimize code for better performance
- **Security enhancements** - Strengthen authentication and encryption

### Documentation
- **API documentation** - Improve endpoint descriptions and examples
- **User guides** - Write tutorials and how-to guides
- **Code comments** - Add inline documentation
- **Wiki updates** - Keep documentation current

### Testing & Quality Assurance
- **Bug reports** - Detailed issue reports with reproduction steps
- **Feature testing** - Test new features and provide feedback
- **Cross-platform testing** - Test on different operating systems
- **Performance testing** - Load testing and benchmarking

### Community Support
- **Answer questions** - Help users in GitHub Discussions
- **Review pull requests** - Provide constructive feedback
- **Mentoring** - Help new contributors get started

## 🚀 Getting Started

### Prerequisites

**Development Environment**:
- **Git** for version control
- **Python 3.11+** with pip
- **Node.js 18+** with npm
- **Docker & Docker Compose** (recommended)
- **Code editor** (VS Code, PyCharm, etc.)

**Optional Tools**:
- **pre-commit** for code quality checks
- **pytest** for Python testing
- **Jest** for JavaScript testing

### Fork and Clone

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/your-username/bitlynq-torrent-client.git
   cd bitlynq-torrent-client
   ```

3. **Add upstream remote**:
   ```bash
   git remote add upstream https://github.com/adityasanehi/bitlynq-torrent-client.git
   ```

### Development Setup

**Option 1: Docker (Recommended)**
```bash
# Copy environment template
cp .env.docker .env

# Start development environment
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up -d

# Install pre-commit hooks
pip install pre-commit
pre-commit install
```

**Option 2: Manual Setup**
```bash
# Backend setup
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
pip install -r requirements-dev.txt

# Frontend setup
cd ../frontend
npm install

# Create development environment
cp .env.example .env
# Edit .env with your development settings
```

## 🔄 Development Workflow

### 1. Create Feature Branch

```bash
# Update main branch
git checkout main
git pull upstream main

# Create feature branch
git checkout -b feature/your-feature-name
```

### 2. Make Changes

**Backend Development**:
```bash
cd backend
source venv/bin/activate

# Run backend with hot reload
uvicorn main:app --reload --host 0.0.0.0 --port 8000

# Run tests
pytest tests/ -v

# Code formatting
black .
isort .

# Type checking
mypy .
```

**Frontend Development**:
```bash
cd frontend

# Start development server
npm run dev

# Run tests
npm test

# Code formatting
npm run format

# Linting
npm run lint
```

### 3. Testing

**Backend Tests**:
```bash
# Unit tests
pytest tests/unit/ -v

# Integration tests
pytest tests/integration/ -v

# API tests
pytest tests/api/ -v

# Coverage report
pytest --cov=. --cov-report=html
```

**Frontend Tests**:
```bash
# Unit tests
npm test

# E2E tests
npm run test:e2e

# Coverage
npm run test:coverage
```

**Manual Testing**:
- Test with real torrents
- Verify WebSocket connections
- Test cloud provider integrations
- Check LAN sync functionality

### 4. Code Quality

**Pre-commit Checks**:
```bash
# Run all pre-commit hooks
pre-commit run --all-files

# Individual tools
black --check .
flake8 .
mypy .
eslint frontend/src/
```

**Security Checks**:
```bash
# Python security scanning
bandit -r backend/

# Node.js security audit
npm audit

# Dependency vulnerability check
safety check
```

## 📝 Coding Standards

### Python (Backend)

**Style Guidelines**:
- Follow **PEP 8** style guide
- Use **Black** for code formatting
- Use **isort** for import sorting
- Use **type hints** for all functions
- Maximum line length: **88 characters**

**Code Structure**:
```python
"""Module docstring describing the module purpose."""

from typing import Optional, List
import asyncio

from fastapi import HTTPException
from pydantic import BaseModel


class TorrentModel(BaseModel):
    """Pydantic model for torrent data."""
    hash: str
    name: str
    size: int
    progress: float


async def add_torrent(magnet: str) -> TorrentModel:
    """Add a new torrent from magnet link.
    
    Args:
        magnet: Magnet link string
        
    Returns:
        TorrentModel: Created torrent object
        
    Raises:
        HTTPException: If magnet link is invalid
    """
    if not magnet.startswith("magnet:"):
        raise HTTPException(400, "Invalid magnet link")
    
    # Implementation here
    return TorrentModel(...)
```

**Testing Standards**:
```python
import pytest
from fastapi.testclient import TestClient


class TestTorrentAPI:
    """Test class for torrent API endpoints."""
    
    def test_add_torrent_success(self, client: TestClient):
        """Test successful torrent addition."""
        response = client.post(
            "/torrent/add",
            json={"magnet": "magnet:?xt=urn:btih:..."},
            headers={"Authorization": "Bearer test-key"}
        )
        assert response.status_code == 200
        assert "hash" in response.json()
    
    def test_add_torrent_invalid_magnet(self, client: TestClient):
        """Test torrent addition with invalid magnet."""
        response = client.post(
            "/torrent/add",
            json={"magnet": "invalid-link"},
            headers={"Authorization": "Bearer test-key"}
        )
        assert response.status_code == 400
```

### JavaScript/React (Frontend)

**Style Guidelines**:
- Use **ES6+** syntax
- Use **functional components** with hooks
- Use **Prettier** for code formatting
- Use **ESLint** for linting
- Maximum line length: **80 characters**

**Component Structure**:
```javascript
import React, { useState, useEffect } from 'react';
import PropTypes from 'prop-types';

```javascript
/**
 * TorrentCard component displays torrent information and controls.
 * 
 * @param {Object} props - Component props
 * @param {Object} props.torrent - Torrent data object
 * @param {Function} props.onPause - Callback for pause action
 * @param {Function} props.onResume - Callback for resume action
 */
const TorrentCard = ({ torrent, onPause, onResume }) => {
  const [loading, setLoading] = useState(false);

  const handlePause = async () => {
    setLoading(true);
    try {
      await onPause(torrent.hash);
    } catch (error) {
      console.error('Failed to pause torrent:', error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="bg-gray-800 rounded-lg p-4">
      <h3 className="text-lg font-semibold text-white">{torrent.name}</h3>
      <div className="mt-2">
        <div className="w-full bg-gray-700 rounded-full h-2">
          <div
            className="bg-blue-600 h-2 rounded-full transition-all duration-300"
            style={{ width: `${torrent.progress}%` }}
          />
        </div>
        <p className="text-sm text-gray-400 mt-1">
          {torrent.progress.toFixed(1)}% - {torrent.status}
        </p>
      </div>
      
      <div className="flex justify-end mt-4 space-x-2">
        {torrent.status === 'downloading' ? (
          <button
            onClick={handlePause}
            disabled={loading}
            className="px-4 py-2 bg-red-600 text-white rounded hover:bg-red-700 disabled:opacity-50"
          >
            {loading ? 'Pausing...' : 'Pause'}
          </button>
        ) : (
          <button
            onClick={onResume}
            disabled={loading}
            className="px-4 py-2 bg-green-600 text-white rounded hover:bg-green-700 disabled:opacity-50"
          >
            Resume
          </button>
        )}
      </div>
    </div>
  );
};

TorrentCard.propTypes = {
  torrent: PropTypes.shape({
    hash: PropTypes.string.isRequired,
    name: PropTypes.string.isRequired,
    progress: PropTypes.number.isRequired,
    status: PropTypes.string.isRequired,
  }).isRequired,
  onPause: PropTypes.func.isRequired,
  onResume: PropTypes.func.isRequired,
};

export default TorrentCard;
```

**Testing Standards**:
```javascript
import React from 'react';
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import '@testing-library/jest-dom';
import TorrentCard from './TorrentCard';

describe('TorrentCard', () => {
  const mockTorrent = {
    hash: 'abc123',
    name: 'Test Movie (2024)',
    progress: 45.5,
    status: 'downloading',
  };

  const mockOnPause = jest.fn();
  const mockOnResume = jest.fn();

  beforeEach(() => {
    jest.clearAllMocks();
  });

  it('renders torrent information correctly', () => {
    render(
      <TorrentCard
        torrent={mockTorrent}
        onPause={mockOnPause}
        onResume={mockOnResume}
      />
    );

    expect(screen.getByText('Test Movie (2024)')).toBeInTheDocument();
    expect(screen.getByText('45.5% - downloading')).toBeInTheDocument();
  });

  it('calls onPause when pause button is clicked', async () => {
    render(
      <TorrentCard
        torrent={mockTorrent}
        onPause={mockOnPause}
        onResume={mockOnResume}
      />
    );

    fireEvent.click(screen.getByText('Pause'));

    await waitFor(() => {
      expect(mockOnPause).toHaveBeenCalledWith('abc123');
    });
  });
});
```

## 🐛 Bug Reports

### Before Reporting

1. **Search existing issues** to avoid duplicates
2. **Update to latest version** and test again
3. **Check documentation** for known issues
4. **Test in clean environment** if possible

### Bug Report Template

```markdown
**Bug Description**
A clear and concise description of what the bug is.

**To Reproduce**
Steps to reproduce the behavior:
1. Go to '...'
2. Click on '...'
3. Scroll down to '...'
4. See error

**Expected Behavior**
A clear description of what you expected to happen.

**Screenshots**
If applicable, add screenshots to help explain your problem.

**Environment:**
- OS: [e.g. Ubuntu 22.04, Windows 11, macOS 13]
- Browser: [e.g. Chrome 120, Firefox 121]
- BitLynq Version: [e.g. 1.0.0]
- Installation Method: [Docker, Manual]

**Logs**
```
Paste relevant log output here
```

**Additional Context**
Add any other context about the problem here.
```

## ✨ Feature Requests

### Feature Request Template

```markdown
**Is your feature request related to a problem?**
A clear description of what the problem is. Ex. I'm always frustrated when [...]

**Describe the solution you'd like**
A clear description of what you want to happen.

**Describe alternatives you've considered**
A clear description of any alternative solutions or features you've considered.

**Use Case**
Describe specific scenarios where this feature would be useful.

**Implementation Ideas**
If you have ideas about how this could be implemented, share them here.

**Additional Context**
Add any other context or screenshots about the feature request here.
```

## 🔍 Pull Request Guidelines

### Before Submitting

1. **Create an issue** first to discuss major changes
2. **Test thoroughly** on multiple platforms if possible
3. **Update documentation** as needed
4. **Add tests** for new functionality
5. **Follow coding standards** and run pre-commit checks

### Pull Request Template

```markdown
## Description
Brief description of what this PR does.

## Type of Change
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update

## Testing
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed
- [ ] Cross-platform testing (if applicable)

## Checklist
- [ ] My code follows the style guidelines of this project
- [ ] I have performed a self-review of my own code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing unit tests pass locally with my changes

## Screenshots (if applicable)
Add screenshots to help explain your changes.

## Related Issues
Fixes #(issue number)
```

### Review Process

1. **Automated checks** must pass (CI/CD pipeline)
2. **Code review** by at least one maintainer
3. **Testing verification** in review environment
4. **Documentation review** if applicable
5. **Final approval** by project maintainer

## 🏗️ Architecture Overview

### Backend Architecture

```
backend/
├── main.py              # FastAPI app entry point
├── api/                 # API route handlers
│   ├── torrents.py      # Torrent management endpoints
│   ├── cloud.py         # Cloud storage endpoints
│   ├── peers.py         # LAN sync endpoints
│   └── settings.py      # Settings endpoints
├── core/                # Core business logic
│   ├── torrent_manager.py   # Torrent operations
│   ├── cloud_manager.py     # Cloud upload logic
│   └── peer_manager.py      # LAN sync logic
├── models/              # Pydantic data models
├── services/            # External service integrations
├── database/            # Database operations
└── utils/               # Utility functions
```

### Frontend Architecture

```
frontend/src/
├── components/          # Reusable UI components
│   ├── common/          # Generic components (Button, Modal, etc.)
│   ├── torrent/         # Torrent-specific components
│   ├── cloud/           # Cloud sync components
│   └── lan/             # LAN sync components
├── pages/               # Page components
├── context/             # React context providers
├── hooks/               # Custom React hooks
├── services/            # API service layer
├── utils/               # Utility functions
└── types/               # TypeScript type definitions
```

### Key Design Patterns

**Backend Patterns**:
- **Dependency Injection** for service management
- **Repository Pattern** for data access
- **Observer Pattern** for real-time updates
- **Strategy Pattern** for cloud providers

**Frontend Patterns**:
- **Container/Presentational** components
- **Custom Hooks** for logic reuse
- **Context API** for state management
- **Render Props** for component composition

## 🧪 Testing Strategy

### Test Types

**Unit Tests**:
- Test individual functions and components
- Mock external dependencies
- Fast execution and isolated

**Integration Tests**:
- Test component interactions
- Use test database
- Verify API contracts

**End-to-End Tests**:
- Test complete user workflows
- Use real browser automation
- Test critical user paths

### Testing Tools

**Backend**:
- **pytest** - Test framework
- **pytest-asyncio** - Async test support
- **httpx** - Async HTTP client for testing
- **factory_boy** - Test data factories
- **freezegun** - Time mocking

**Frontend**:
- **Jest** - Test framework
- **React Testing Library** - Component testing
- **MSW** - API mocking
- **Playwright** - E2E testing
- **Storybook** - Component development

### Test Organization

```
tests/
├── backend/
│   ├── unit/
│   │   ├── test_torrent_manager.py
│   │   ├── test_cloud_manager.py
│   │   └── test_models.py
│   ├── integration/
│   │   ├── test_api_endpoints.py
│   │   ├── test_database.py
│   │   └── test_websockets.py
│   └── e2e/
│       ├── test_torrent_workflow.py
│       └── test_cloud_upload.py
├── frontend/
│   ├── components/
│   │   ├── TorrentCard.test.jsx
│   │   └── AddTorrentModal.test.jsx
│   ├── pages/
│   │   └── Dashboard.test.jsx
│   └── e2e/
│       ├── torrent-management.spec.js
│       └── cloud-sync.spec.js
└── fixtures/            # Shared test data
```

## 📦 Release Process

### Versioning

We follow **Semantic Versioning** (SemVer):
- **MAJOR** version for incompatible API changes
- **MINOR** version for backward-compatible functionality
- **PATCH** version for backward-compatible bug fixes

### Release Checklist

1. **Update version numbers** in relevant files
2. **Update CHANGELOG.md** with new features and fixes
3. **Run full test suite** and ensure all tests pass
4. **Update documentation** for new features
5. **Create release notes** with user-facing changes
6. **Tag release** in Git with version number
7. **Build and publish** Docker images
8. **Deploy to staging** for final testing
9. **Deploy to production** after validation

### Changelog Format

```markdown
## [1.2.0] - 2024-01-15

### Added
- New torrent search functionality
- Support for WebDAV cloud storage
- LAN sync encryption

### Changed
- Improved WebSocket connection stability
- Updated UI with better dark theme
- Enhanced error handling for cloud uploads

### Fixed
- Fixed memory leak in torrent monitoring
- Resolved CORS issues with frontend
- Fixed cloud upload resume functionality

### Deprecated
- Old API endpoints (will be removed in v2.0)

### Security
- Updated dependencies with security patches
- Enhanced API key validation
```

## 🤝 Community Guidelines

### Code of Conduct

We are committed to providing a welcoming and inclusive environment:

1. **Be respectful** - Treat everyone with respect and courtesy
2. **Be inclusive** - Welcome newcomers and help them succeed
3. **Be constructive** - Provide helpful feedback and suggestions
4. **Be patient** - Remember that everyone has different skill levels
5. **Be collaborative** - Work together towards common goals

### Communication Channels

- **GitHub Issues** - Bug reports and feature requests
- **GitHub Discussions** - General questions and community chat
- **Pull Requests** - Code review and collaboration
- **Discord/Slack** - Real-time community support (if available)

### Recognition

Contributors are recognized in:
- **Contributors section** in README
- **Release notes** for significant contributions
- **Hall of Fame** for long-term contributors
- **Special badges** for different types of contributions

## 📚 Learning Resources

### BitLynq Specific
- **Architecture Documentation** - Deep dive into system design
- **API Reference** - Complete endpoint documentation
- **Development Setup** - Detailed setup instructions

### General Skills
- **Python/FastAPI** - [[FastAPI Documentation](https://fastapi.tiangolo.com/)](https://fastapi.tiangolo.com/)
- **React** - [[React Documentation](https://react.dev/)](https://react.dev/)
- **Docker** - [[Docker Documentation](https://docs.docker.com/)](https://docs.docker.com/)
- **Git** - [[Pro Git Book](https://git-scm.com/book)](https://git-scm.com/book)
- **Testing** - [[Testing Best Practices](https://testing-library.com/)](https://testing-library.com/)

### BitTorrent Protocol
- **BitTorrent Specification** - [[BEP-0003](http://bittorrent.org/beps/bep_0003.html)](http://bittorrent.org/beps/bep_0003.html)
- **libtorrent Documentation** - [[libtorrent.org](https://libtorrent.org/)](https://libtorrent.org/)
- **DHT Specification** - [[BEP-0005](http://bittorrent.org/beps/bep_0005.html)](http://bittorrent.org/beps/bep_0005.html)

## 🆘 Getting Help

### For Contributors

1. **Read the documentation** thoroughly first
2. **Search existing issues** for similar problems
3. **Ask in GitHub Discussions** for general questions
4. **Create an issue** for specific bugs or features
5. **Join community chat** for real-time help

### For Maintainers

If you're interested in becoming a maintainer:

1. **Consistent contributions** over time
2. **Quality code** and helpful reviews
3. **Community involvement** and support
4. **Understanding** of project goals and architecture

Contact current maintainers to express interest.

## 🎉 Thank You!

Thank you for your interest in contributing to BitLynq! Every contribution, no matter how small, helps make this project better for everyone. Whether you're fixing a typo, reporting a bug, or implementing a major feature, your efforts are appreciated.

**Happy coding!** 🚀

---

**Quick Links**:
- [[Installation Guide](https://github.com/adityasanehi/bitlynq-client/wiki/Installation)](Installation)
- [[API Documentation](https://github.com/adityasanehi/bitlynq-client/wiki/API)](API)
- [[Configuration Help](https://github.com/adityasanehi/bitlynq-client/wiki/Configuration)](Configuration)
- [[Project Issues](https://github.com/adityasanehi/bitlynq-torrent-client/issues)](https://github.com/adityasanehi/bitlynq-torrent-client/issues)
- [[Community Discussions](https://github.com/adityasanehi/bitlynq-torrent-client/discussions)](https://github.com/adityasanehi/bitlynq-torrent-client/discussions)
