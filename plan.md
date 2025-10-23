# Code Cleanup Plan for awssearch

## Overview
This document outlines identified issues and proposed cleanup steps for the awssearch codebase.

## Priority 1: Critical Security and Compatibility Issues

### 1.1 Security: Unsafe YAML Loading
**File:** `awssearch/cli.py:74`

**Issue:**
```python
return yaml.load(config_fh)  # Unsafe - can execute arbitrary code
```

**Fix:**
```python
return yaml.safe_load(config_fh)
```

**Impact:** Prevents arbitrary code execution vulnerability (CVE-2017-18342)

### 1.2 Python 2 to Python 3 Migration
**Files:** `setup.py`, all Python files

**Issue:** Code targets Python 2.7 which reached EOL in 2020

**Changes Required:**
- Remove `from __future__ import print_function` statements
- Update setup.py classifiers to target Python 3.7+
- Test all functionality with Python 3
- Update shebang lines if needed

**Impact:** Ensures long-term maintainability and security updates

### 1.3 Dependency Updates
**File:** `requirements.txt`

**Issue:** Multiple outdated and vulnerable dependencies

**Updates Needed:**
- PyYAML: 3.12 → latest (>=5.4)
- boto3: 1.4.4 → latest
- botocore: 1.5.4 → latest
- All other dependencies to latest compatible versions

**Impact:** Security patches and bug fixes

## Priority 2: Correctness Issues

### 2.1 Fix Import Statements
**File:** `awssearch/cli.py:15-16`

**Issue:**
```python
from search import SearchEc2Instances, SearchElbInstances
from version import __version__
```

**Fix:**
```python
from .search import SearchEc2Instances, SearchElbInstances
from .version import __version__
```

**Impact:** Prevents import errors when package is installed

### 2.2 Fix Abstract Method Signatures
**File:** `awssearch/search.py:38, 89, 93`

**Issue:** Abstract methods missing `self` parameter

**Example Fix:**
```python
# Before
@abc.abstractmethod
def _get_instances(account, region):
    pass

# After
@abc.abstractmethod
def _get_instances(self, account, region):
    pass
```

**Impact:** Correct OOP implementation

### 2.3 Fix Variable Name Reuse
**File:** `awssearch/cli.py:60`

**Issue:**
```python
parser_ec2 = subparsers.add_parser('elb', ...)  # Wrong variable name
```

**Fix:**
```python
parser_elb = subparsers.add_parser('elb', ...)
```

**Impact:** Code clarity and potential bug prevention

### 2.4 Fix Inconsistent Return Values
**Files:** `awssearch/instances.py` (multiple match methods)

**Issue:** Match methods don't explicitly return False

**Affected Methods:**
- `_match_tags` (line 159)
- `_match_securitygroups` (line 173)
- `_match_ip` (line 187)
- `_match_state` (line 202)
- `_match_name` (line 215)
- `_match_id` (line 228)
- `ElbInstance.match` (line 432)

**Fix Pattern:**
```python
def _match_tags(self, match_tags):
    instance_tags = [...]
    matches = {...}
    if len(matches) == len(match_tags):
        return True
    return False  # Add explicit return
```

**Impact:** Prevents None returns causing unexpected behavior

## Priority 3: Code Quality Improvements

### 3.1 Fix Typos in Documentation
**Files and Locations:**
- `cli.py:3`: "searchiing" → "searching"
- `search.py:1`: "repressent" → "represent"
- `search.py:22`: "Contructor" → "Constructor"
- `search.py:26`: "confg" → "config"
- `search.py:43`: "tyoe" → "type"
- `search.py:100`: "instanecs" → "instances"
- `instances.py:443`: "thss" → "this"

### 3.2 Replace List Comprehension Side Effects
**File:** `awssearch/search.py:125`

**Issue:**
```python
[table_data.append(self._get_instance_data(instance, verbose, print_format='table'))
 for instance in self.instances]
```

**Fix:**
```python
for instance in self.instances:
    table_data.append(self._get_instance_data(instance, verbose, print_format='table'))
```

**Impact:** Follows Python best practices (list comprehensions should be used for creating lists, not side effects)

### 3.3 Remove or Implement Unused Method
**File:** `awssearch/search.py:81-86`

**Issue:** `_print_long_format` raises NotImplementedError

**Options:**
1. Remove the method if not needed
2. Implement the functionality if planned

### 3.4 Improve Error Handling
**Files:** Multiple

**Improvements Needed:**
- Add validation for config file structure in `parse_config()`
- Handle missing or malformed YAML config gracefully
- Add try/except blocks for AWS API calls
- Provide helpful error messages for common issues

### 3.5 Consistent Dictionary Formatting
**File:** `awssearch/search.py:109, 139-141`

**Issue:** Inconsistent whitespace in dictionary literals

**Fix:** Follow PEP 8 guidelines consistently

## Priority 4: Enhancements

### 4.1 Add Type Hints
**Files:** All Python files

**Example:**
```python
def parse_config() -> dict:
    """Return a dict representing the configuration"""
    try:
        with open(os.path.expanduser('~/.awssearch.yml')) as config_fh:
            return yaml.safe_load(config_fh)
    except IOError:
        raise IOError("please configure ~/.awssearch.yml")
```

**Impact:** Better IDE support, documentation, and type checking

### 4.2 Add Unit Tests
**New Directory:** `tests/`

**Test Coverage Needed:**
- Configuration parsing
- Instance filtering logic
- Match methods
- Output formatting (table/JSON)
- Error handling

### 4.3 Reduce Code Duplication
**Files:** `awssearch/instances.py`

**Issue:** Similar printable value formatting logic in Ec2Instance and ElbInstance

**Recommendation:** Extract common patterns to parent AWSInstance class

### 4.4 Modernize String Formatting (Python 3.6+)
**Files:** All Python files

**Change:** Convert `.format()` to f-strings where appropriate

**Example:**
```python
# Before
print("unsupported AWS resource: {}".format(args.resource))

# After
print(f"unsupported AWS resource: {args.resource}")
```

## Implementation Order

1. **Phase 1: Critical Fixes**
   - Fix YAML security issue (2.1)
   - Update dependencies (1.3)
   - Fix import statements (2.1)

2. **Phase 2: Correctness**
   - Fix abstract method signatures (2.2)
   - Fix variable name reuse (2.3)
   - Fix return values (2.4)
   - Fix typos (3.1)

3. **Phase 3: Python 3 Migration**
   - Update Python version requirements (1.2)
   - Remove `__future__` imports
   - Test all functionality

4. **Phase 4: Code Quality**
   - Fix list comprehension anti-pattern (3.2)
   - Add error handling (3.4)
   - Clean up formatting (3.5)

5. **Phase 5: Enhancements**
   - Add type hints (4.1)
   - Add unit tests (4.2)
   - Reduce duplication (4.3)
   - Modernize string formatting (4.4)

## Testing Strategy

After each phase:
1. Run manual tests with sample AWS credentials
2. Test EC2 instance search functionality
3. Test ELB instance search functionality
4. Test JSON and table output formats
5. Test error conditions (missing config, invalid credentials)

## Success Criteria

- [ ] No security vulnerabilities
- [ ] Python 3.7+ compatible
- [ ] All imports working correctly
- [ ] All abstract methods properly defined
- [ ] Consistent return values
- [ ] No typos in documentation
- [ ] Code follows PEP 8 guidelines
- [ ] Basic test coverage (>70%)
- [ ] All manual test cases passing
