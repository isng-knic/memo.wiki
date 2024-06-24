`  const [data, setData] = useState([]);

  useEffect(() => {
    fetchData(); // fetchData関数を実行
  }, []);

  const fetchData = () => {
    const mockData = [
      { id: 1, name: 'a', email: 'a@example.com' },
      { id: 2, name: 'b', email: 'b@example.com' },
      { id: 3, name: 'c', email: 'c@example.com' }
    ];
    
    setTimeout(() => {
      setData(mockData); // データをセットする
    }, 2000); // 2秒待つ
  };

  return (
          {data.map(item => (
            <tr key={item.id}>
              <td>{item.id}</td>
              <td>{item.name}</td>
              <td>{item.email}</td>
            </tr>
          ))}
  );
};
`