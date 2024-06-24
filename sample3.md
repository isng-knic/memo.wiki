const DataTableByDate: React.FC = () => {
    const [tableData, setTableData] = useState<{ [date: string]: DataItem[] }>({});

    // コンポーネントのマウント時にデータを設定
    useEffect(() => {
        // ここではサンプルのモックデータをセットしますが、実際にはAPIからデータを取得することになります
        setTableData(groupDataByDate(mockData));
    }, []);

    // 日付ごとにデータをグループ化する関数
    const groupDataByDate = (data: DataItem[]): { [date: string]: DataItem[] } => {
        return data.reduce((acc, item) => {
            const date = item.date;
            if (!acc[date]) {
                acc[date] = [];
            }
            acc[date].push(item);
            return acc;
        }, {} as { [date: string]: DataItem[] });
    };

    // テーブルを表示するための関数
    const generateTable = (): JSX.Element[] => {
        return Object.keys(tableData).map(date => (
            <div key={date}>
                <h3>{date}</h3>
                <table>
                    <thead>
                        <tr>
                            <th>Date</th>
                            <th>Value</th>
                        </tr>
                    </thead>
                    <tbody>
                        {tableData[date].map((item, index) => (
                            <tr key={index}>
                                <td>{item.date}</td>
                                <td>{item.value}</td>
                            </tr>
                        ))}
                    </tbody>
                </table>
            </div>
        ));
    };

    return (
        <div>
            {/* テーブルを表示 */}
            {generateTable()}
        </div>
    );
};

export default DataTableByDate;