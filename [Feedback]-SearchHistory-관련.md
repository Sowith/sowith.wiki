# 상황 설명
아래와 같은 세 개의 컴포넌트 활용에 대한 피드백 요청입니다.

## SearchHistory
검색 기록 컴포넌트입니다.
`SearchBar` 컴포넌트를 사용하는 페이지에서 숨김 처리 되어 있다가, 사용자가 `SearchBar` 컴포넌트의 input 요소를 클릭 할 경우 렌더링됩니다.
```jsx
import { useState, useEffect } from 'react';
import { styled } from 'styled-components';
import {
  HistoryItem,
  HistoryItemProps,
} from '../../components/search/SearchHistoryItem';

import soWithLogo from '../../assets/icon/icon-sowith-heart.svg';

interface SearchHistoryProps {
  onCancel: () => void;
}

export default sampleData;

// sampleData 코드 숨김

export const SearchHistory: React.FC<SearchHistoryProps> = ({ onCancel }) => {
  const [searchHistoryData, setSearchHistoryData] = useState(sampleData);
  const [userSearchHistory, setUserSearchHistory] = useState<boolean>(true);

  useEffect(() => {
    if (searchHistoryData.length === 0) {
      setUserSearchHistory(false);
    }
  }, [searchHistoryData]);

  const handleDeleteHistoryItem = (index: number) => {
    const updatedData = [...searchHistoryData];
    updatedData.splice(index, 1);
    setSearchHistoryData(updatedData);
  };

  return (
    <>
      <h1 className="a11y-hidden">검색 페이지</h1>
      <Container>
        {userSearchHistory && (
          <YesSearchHistory>
            <SearchStatus>
              <p>최근 검색 기록</p>
              <button onClick={onCancel}>취소</button>
            </SearchStatus>

            <SearchHistoryList>
              {searchHistoryData.map((data, index) => (
                <HistoryItem
                  key={index}
                  {...(data as HistoryItemProps)}
                  onDelete={() => handleDeleteHistoryItem(index)}
                />
              ))}
            </SearchHistoryList>
          </YesSearchHistory>
        )}

        {!userSearchHistory && (
          <NoSearchHistory>
            <SearchStatus>
              <p>최근 검색 기록</p>
              <button onClick={onCancel}>취소</button>
            </SearchStatus>
            <NoSearchHistoryIcon>
              <img src={soWithLogo} alt="SoWith Logo" />
              <span>검색 기록이 없어요</span>
            </NoSearchHistoryIcon>
          </NoSearchHistory>
        )}
      </Container>
    </>
  );
};

// styled component 코드 숨김
```

## SearchBar
검색 바 컴포넌트입니다.
사용자가 해당 컴포넌트의 input 요소를 클릭하면 `SearchHistory` 컴포넌트가 렌더링됩니다.
```jsx
import styled from 'styled-components';

import { BackButton } from 'components/common/BackButton';
import search from '../../assets/icon/icon-search.svg';

interface SearchBarProps {
  onInputClick: () => void;
}

export const SearchBar: React.FC<SearchBarProps> = ({ onInputClick }) => {
  const handleSearchButtonClick = (): void => {
    console.log('SearchButton has been clicked!');
  };

  return (
    <SearchBarContainer>
      <BackButton />
      <SearchArea>
        <SearchInput
          type="text"
          placeholder="검색어를 입력하세요"
          onClick={onInputClick}
        />
        <SearchButton onClick={handleSearchButtonClick} />
      </SearchArea>
    </SearchBarContainer>
  );
};

// styled component 코드는 숨김
```

## SearchMainPage
검색 메인 페이지 컴포넌트입니다.
아래 코드와 같이 `SearchBar` 컴포넌트와 인기 태그 리스트인 `SearchTrendingTagList` 컴포넌트가`MainTopNav` 라는 상위 컴포넌트로 묶여 있습니다.
```jsx
<MainTopNav>
  <SearchBar onInputClick={handleInputClick} />
  <SearchTrendingTagList />
</MainTopNav>
```
|                                SearchBar Input 클릭 전                        | SearchBar Input 클릭 후|                                                        
| :-------------------------------------------------------------------------------------------------------------------: | :------: |
|![SearchMainPage](https://github.com/Sowith/sowith/assets/113353436/10dfe416-cf44-4036-9f2d-ec0ca22f74de)| ![SearchMainPage2](https://github.com/Sowith/sowith/assets/113353436/5642ec16-11b9-4916-aed9-7548648b2654) | 

현재 문제는 위 사진과 같이 input 요소가 클릭될 경우, `SearchHistory` 가 렌더링 될 때 `SearchTrendingTagList` 가 그대로 남아 있어서 추가적인 수정이 필요하다는 점입니다.

아래와 같이 두 가지 해결방안을 생각 중입니다:

1. `onInputClick` 함수가 실행될 때, `MainTopNav` 대신 SearchBar 컴포넌트만 조건부로 렌더링 되도록 수정한다.
2. `SearchHistory` 컴포넌트를 페이지 컴포넌트로 만들어서, `SearchBar`의 input을 클릭할 경우 SearchHistory 페이지로 이동하도록 디자인과 로직을 수정한다.

두 방법 다 실현 가능한데, 어떤 방법이 더 나을지 고민중이라 피드백 요청을 남깁니다.

# 피드백
## [nkEllaaa](https://github.com/nkEllaaa)
**2번 방법이 좋을 것 같습니다 ❤️🧡2️⃣🧡❤️**
(`SearchHistory` 컴포넌트를 페이지 컴포넌트로 만들어서, `SearchBar`의 input을 클릭할 경우 SearchHistory 페이지로 이동)

<이유>
1. `SearchTrendingTagList` 는 오직 검색 메인의 인기 부분에서 사용되는 컴포넌트
2. 기획상 검색 메인에서 인풋을 누르면 검색 페이지로 이동하고,
3. 키워드를 검색했을 때, 해당 키워드에 대한 계정, 그룹, 폴더, 태그 등으로 분기처리되어 보여지는 뎁스이기 때문입니다!
![검색 페이지 뎁스](https://github.com/Sowith/sowith/assets/113353436/df663b51-e929-4cd0-a35c-023152aa0197)
