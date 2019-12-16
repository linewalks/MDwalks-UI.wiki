# styled-components 테스트하기 
button.js 의 테스트 코들를 작성하면서 이렇게 기록을 남긴다

`jest-styled-components`, `react-test-renderer` 를 이용하였다. 사용방법은 아래와 같다(자세한 내용은 [문서](https://github.com/styled-components/jest-styled-components#usage) 참조)

```
import React from 'react'
import styled from 'styled-components'
import renderer from 'react-test-renderer'
import 'jest-styled-components'

const Button = styled.button`
  color: red;
`

test('it works', () => {
  const tree = renderer.create(<Button />).toJSON()
  expect(tree).toMatchSnapshot()
  expect(tree).toHaveStyleRule('color', 'red')
})
```

아쉽게도 Object 를 한번에 확인해주는 method 는 지원해주지 않는다. 그래서 하나 만들었다
```
const toHaveStyleRules = (component, property, options) => {
  let hyphen = ''
  _.each(property, (value, key) => {
    hyphen = key.replace(/([A-Z])/g, (g) => `-${g[0].toLowerCase()}`)
    expect(component).toHaveStyleRule(hyphen, value, options)
  })
}
```

keyframe 을 체크하는 방법은 찾지 못 했다
extends 으로 만들면 좋을 듯 하다 [참고 문서](https://jest-bot.github.io/jest/docs/expect.html#expectextendmatchers)
