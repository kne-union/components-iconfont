<!--START_SECTION:DOC_MD-->

# ColorfulFont

### 概述

彩色字体


### 示例

#### 示例样式

```scss
.item {
  width: 150px;
  word-break: break-all;
}
```

#### 示例代码

- 这里填写示例标题
- 这里填写示例说明
- _ColorfulFont(@components/ColorfulFont),remoteLoader(@kne/remote-loader),antd(antd)

```jsx
const { default: ColorfulFont } = _ColorfulFont;
const { createWithRemoteLoader } = remoteLoader;
const { Space, Slider } = antd;
const { useState } = React;
const BaseExample = createWithRemoteLoader({
  modules: ['components-core:Icon']
})(({ remoteModules }) => {
  const [value, setValue] = useState(30);
  const [Icon] = remoteModules;
  return (
    <ColorfulFont>
      {({ list }) => {
        return (
          <Space direction="vertical">
            <Space>
              <div>调整大小:</div>
              <Slider style={{ width: 100 }} max={60} min={12} value={value} onChange={setValue} />
              <div>{value}px</div>
            </Space>
            <Space wrap align="top" size="large">
              {list.map(({ name }) => {
                return (
                  <Space className="item" direction="vertical" align="center" key={name}>
                    <Icon type={name} size={value} colorful />
                    <div>{name}</div>
                  </Space>
                );
              })}
            </Space>
          </Space>
        );
      }}
    </ColorfulFont>
  );
});

render(<BaseExample />);

```

### API

| 属性名 | 说明 | 类型 | 默认值 |
| ------ | ---- | ---- | ------ |

# CountyFlag

### 概述

国旗图标


### 示例

#### 示例样式

```scss
.item {
  width: 150px;
  word-break: break-all;
}
```

#### 示例代码

- 这里填写示例标题
- 这里填写示例说明
- _CountyFlag(@components/CountyFlag),remoteLoader(@kne/remote-loader),antd(antd)

```jsx
const { default: CountyFlag } = _CountyFlag;
const { createWithRemoteLoader } = remoteLoader;
const { Space, Slider } = antd;
const { useState } = React;
const BaseExample = createWithRemoteLoader({
  modules: ['components-core:Image']
})(({ remoteModules }) => {
  const [Image] = remoteModules;
  const [value, setValue] = useState(30);
  return (
    <CountyFlag>
      {({ list }) => (
        <Space direction="vertical">
          <Space>
            <div>调整大小:</div>
            <Slider style={{ width: 100 }} max={60} min={12} value={value} onChange={setValue} />
            <div>{value}px</div>
          </Space>
          <Space wrap align="top" size="large">
            {list.map(item => {
              return (
                <Space className="item" direction="vertical" align="center" key={item.country_id}>
                  <Image.Avatar src={item.iconPath} size={value} />
                  <div>{item.country_name_en}</div>
                  <div>{item.country_name_cn}</div>
                </Space>
              );
            })}
          </Space>
        </Space>
      )}
    </CountyFlag>
  );
});

render(<BaseExample />);

```

### API

| 属性名 | 说明 | 类型 | 默认值 |
| ------ | ---- | ---- | ------ |

# Font

### 概述

黑白字体


### 示例

#### 示例样式

```scss
.item {
  width: 150px;
  word-break: break-all;
}
```

#### 示例代码

- 这里填写示例标题
- 这里填写示例说明
- _Font(@components/Font),remoteLoader(@kne/remote-loader),antd(antd)

```jsx
const { default: Font } = _Font;
const { createWithRemoteLoader } = remoteLoader;
const { Space, Slider } = antd;
const { useState } = React;
const BaseExample = createWithRemoteLoader({
  modules: ['components-core:Icon']
})(({ remoteModules }) => {
  const [value, setValue] = useState(30);
  const [Icon] = remoteModules;
  return (
    <Font>
      {({ list }) => {
        return (
          <Space direction="vertical">
            <Space>
              <div>调整大小:</div>
              <Slider style={{ width: 100 }} max={60} min={12} value={value} onChange={setValue} />
              <div>{value}px</div>
            </Space>
            <Space wrap align="top" size="large">
              {list.map(({ name, font_class }) => {
                return (
                  <Space className="item" direction="vertical" align="center" key={name}>
                    <Icon type={font_class} size={value} />
                    <div>{name}</div>
                  </Space>
                );
              })}
            </Space>
          </Space>
        );
      }}
    </Font>
  );
});

render(<BaseExample />);

```

### API

| 属性名 | 说明 | 类型 | 默认值 |
| ------ | ---- | ---- | ------ |

# FontAi

### 概述

AI 视频面试


### 示例

#### 示例样式

```scss
.item {
  width: 150px;
  word-break: break-all;
}
```

#### 示例代码

- 这里填写示例标题
- 这里填写示例说明
- _FontAi(@components/FontAi),remoteLoader(@kne/remote-loader),antd(antd)

```jsx
const { default: FontAi } = _FontAi;
const { createWithRemoteLoader } = remoteLoader;
const { Space, Slider } = antd;
const { useState } = React;
const BaseExample = createWithRemoteLoader({
  modules: ['components-core:Icon']
})(({ remoteModules }) => {
  const [value, setValue] = useState(30);
  const [Icon] = remoteModules;
  return (
    <FontAi>
      {({ list }) => {
        return (
          <Space direction="vertical">
            <Space>
              <div>调整大小:</div>
              <Slider style={{ width: 100 }} max={60} min={12} value={value} onChange={setValue} />
              <div>{value}px</div>
            </Space>
            <Space wrap align="top" size="large">
              {list.map(({ name, font_class }) => {
                console.log('font_class', font_class);
                return (
                  <Space className="item" direction="vertical" align="center" key={name}>
                    <Icon className="iconfont-ai" prefix="icon-" type={font_class} size={value} />
                    <div>{name}</div>
                  </Space>
                );
              })}
            </Space>
          </Space>
        );
      }}
    </FontAi>
  );
});

render(<BaseExample />);

```

### API

| 属性名 | 说明 | 类型 | 默认值 |
| ------ | ---- | ---- | ------ |

<!--END_SECTION:DOC_MD-->
