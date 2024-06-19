      // function Example() {
      //     return <h1>Hello Components</h1>;
      // }

      // POINT コンポーネントの先頭は大文字とする
      // POINT JSXが複数行の時は()で括る
      const Example = () => (
        <div>
          <h1>Hello Components</h1>
        </div>
      );

      // POINT map関数でJSXの配列を作成
      const helloAnimals = animals.map((animal) => {
      return <li>Hello {animal}</li>;
      });
      {helloAnimals} 