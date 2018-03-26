# Weird Typescript Wisdom

TypeScript is great, but sometimes it requires some rather strange 🔮 incantations, especially when working with external libraries.

## Regarding `InjectedIntlProps` from `react-intl`

When using `react-intl`'s higher order component functionality, some incantations are required. When defining a component, it's necessary to express that the component's props are actually (your props) ∪ (internationalization injector). This can be done via the `&` operator, as follows:

```typescript
interface SomeProps {
    prop1: number;
}

interface SomeState {
    state1: number;
}

class SomeComponent extends React.Component<SomeProps & InjectedIntlProps, SomeState> {
    constructor(props: SomeProps & InjectedIntlProps) {
        super(props);
        // ...
    }
    // ...
}

export default injectIntl<SomeProps>(SomeComponent);
```

If the union type is used often, it might be cleaner to create a type alias:

```typescript
type SomePropsWithIntl = SomeProps & InjectedIntlProps;
```