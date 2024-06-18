ファイルが長い対応

git config --system core.longpaths true

git status

今自分のいるブランチ確認
git branch
git branch --list

ブランチ移動
git checkout develop

develop最新
git pull origin develop
git pull origin feature/・・・

ローカルの編集戻し
git checkout .
git checkout -- ファイル名

feature作成
git branch feature/・・・
git checkout feature/・・・

ブランチ削除
git branch -d feature/・・・
git branch -D feature/・・・

ステージに挙げる
git add .

コンフリクトを戻す
git merge --abort

memo

import React, { useState } from 'react';

const CitySelector = () => {
  // 状態管理用のフックを定義する
  const [selectedState, setSelectedState] = useState(''); // 選択された州
  const [cities, setCities] = useState([]); // 選択された州に対応する都市のリスト

  // セレクトボックスが変更されたときの処理
  const handleStateChange = (e) => {
    const state = e.target.value; // 選択された州の値を取得
    setSelectedState(state); // 選択された州を更新

    // 選択された州に応じて都市のリストを更新する（ここでは仮のデータ）
    switch (state) {
      case 'California':
        setCities(['Los Angeles', 'San Francisco', 'San Diego']);
        break;
      case 'Texas':
        setCities(['Houston', 'Austin', 'Dallas']);
        break;
      default:
        setCities([]); // デフォルトでは空のリストにする
        break;
    }
  };

  return (
    <div>
      <h2>都市を選択してください</h2>
      {/* 州の選択用のセレクトボックス */}
      <select value={selectedState} onChange={handleStateChange}>
        <option value="">州を選択</option>
        <option value="California">California</option>
        <option value="Texas">Texas</option>
      </select>
      
      {/* 都市の選択用のセレクトボックス */}
      <select>
        {/* 都市のリストをマップしてオプションを生成 */}
        {cities.map((city, index) => (
          <option key={index} value={city}>
            {city}
          </option>
        ))}
      </select>
    </div>
  );
};

export default CitySelector;