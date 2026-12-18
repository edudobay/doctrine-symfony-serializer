## 0.5.2

- Fix `#[Context]` on serialized fields with Symfony 8, which removed the attribute's getters (`getContext()` etc.): the public properties are used when they exist (Symfony >= 7.4), the getters otherwise.
- Fix the PHP 8.5 deprecation: stop calling `ReflectionProperty::setAccessible()`, which has had no effect since PHP 8.1.

## 0.5.0

### Breaking changes

- Require Symfony >= 7.3.
- Drop support for (PHPDoc) Annotations, supporting only Attributes:
    - replace `@Symfony\Component\Serializer\Annotation\Context` with `#Symfony\Component\Serializer\Attribute\Context`.
