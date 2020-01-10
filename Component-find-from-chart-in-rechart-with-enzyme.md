BarChart 의 하위 Component 는 enzyme 의 find 를 사용해서 찾을 수 없다
```
import _ from 'lodash'
import { mount } from 'enzyme'

import {
  BarChart,
  YAxis,
  Bar,
} from 'recharts'

const wrapper = mount(
  <BarChart>
    <YAxis />
    <Bar />
    {
      _.map(_.range(0, 2), () => <Bar />)
    }
  </BarChart>
)

wrapper.find(Bar) // not found
```

wrapper의 children 는 아래처럼되어 있다
```
[
  {
    '$$typeof': Symbol(react.element),
    type: {
      displayName: 'YAxis',
      ...
    },
    ...
  {
    '$$typeof': Symbol(react.element),
    type: {      
      displayName: 'Bar',
      ...
    },
    ...
  },
  [
    {
      '$$typeof': Symbol(react.element),
      ...
    },
    {
      '$$typeof': Symbol(react.element),
      ...
    },
  ]
]
```

displayName 를 key 로 찾게 함수를 만들어 보았다
```
const match = (props, Tag) => props.type && props.type.displayName === Tag.displayName
const findReChartTag = (root, Tag) => (
  _.chain(root)
    .flatMapDeep()
    .find((props) => match(props, Tag))
    .value()
)

findReChartTag(wrapper, Bar) // find 로 처음으로 매칭되는 Component 를 반환한다
```

위 함수는 `_.map(_.range(0, 2), () => <Bar />)` 로 만들어진 Bar 는 찾지 못 한다
그리고 하나만 반환한다

매칭 되는 것을 다 반환하고, logic 으로 만들어진 부분도 검색대상이 되게 해보았다
```
const findReChartTags = (root, Tag) => {
  return _.chain(root)
    .flatMapDeep()
    .filter((props) => match(props, Tag))
    .value()
}

findReChartTags(wrapper, Bar) 
```


