

## Declaration

static public Rect Graph(GUIContent content, List<float> srcs, params UnityEngine.GUILayoutOption[] options)

static public Rect Graph(GUIContent content, List<float> srcs, int index, params UnityEngine.GUILayoutOption[] options)

static public Rect Graph(GUIContent content, List<float> srcs, int index, Color color, params UnityEngine.GUILayoutOption[] options)

static public Rect Graph(GUIContent content, List<float> srcs, int index, Color color, int select, Color selectColor, params UnityEngine.GUILayoutOption[] options)

static public Rect Graph(GUIContent content, List<float> srcs, int index, Color color, int select, Color selectColor, GUIStyle style, params UnityEngine.GUILayoutOption[] options)


## Parameters
|Name|Description|
|:---|:---|
|content|グラフのタイトル|
|srcs|グラフを描画するデータ|
|index|描画を開始するデータへのインデックス|
|color|グラフの色|
|select|強調表示を行うデータへのインデックス|
|selectColor|強調表示を行う色|
|options|See Also: GUILayout.Width, GUILayout.Height, GUILayout.MinWidth, GUILayout.MaxWidth, GUILayout.MinHeight, GUILayout.MaxHeight, GUILayout.ExpandWidth, GUILayout.ExpandHeight.|

## Description

グラフを描画します。

<img src="https://user-images.githubusercontent.com/29646672/136915672-6a080991-e69d-4654-877d-5c0e86eefee8.gif" width="480">


```:C#
    public void OnGUI()
    {
        UnityEditor.EditorGUILayout.BeginHorizontal();
        {
            UnityEditor.EditorGUILayout.BeginVertical();
            {
                UnityEditor.EditorGUILayout.LabelField("UTJ.EditorGUILayout.Graph Sample");
                UnityEditor.EditorGUILayout.Space();
                UnityEditor.EditorGUILayout.LabelField("Mouse Position (" + Event.current.mousePosition.x + "," + Event.current.mousePosition.y + ")");                
            }
            UnityEditor.EditorGUILayout.EndVertical();

            UnityEditor.EditorGUILayout.BeginVertical();
            {
                var rect = UTJ.EditorGUILayout.Graph(new GUIContent("TEST"), list, mSlider, Color.blue, mSelect, Color.red, GUILayout.Height(300));
                if (rect.Contains(Event.current.mousePosition))
                {
                    mSelect = (int)(Event.current.mousePosition.x - rect.x);
                }


                var sub = (int)(list.Count - rect.width);
                sub = Mathf.Max(sub, 0);
                mSlider = UnityEditor.EditorGUILayout.IntSlider(mSlider, 0, sub);

                UnityEditor.EditorGUILayout.LabelField("GrapRect("+ rect.x + "," + rect.y + "," + rect.width + "," + rect.height + ")");

            }
            UnityEditor.EditorGUILayout.EndVertical();
        }
        UnityEditor.EditorGUILayout.EndHorizontal();
    }
```
