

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

![8d4c3fb3724acaf3fbbf19422b2a38b1](https://user-images.githubusercontent.com/29646672/136912508-962dbc8e-4863-487b-b0cd-46cd167fe4ac.gif)

```:C#
    private void OnGUI()
    {

        GUILayout.BeginHorizontal();
        {
            GUILayout.BeginVertical();
            {
                GUILayout.Label("UTJ.IMGUIExtentions.GUILayout Sample");
                GUILayout.Space(2);                
                GUILayout.Label(string.Format("Mouse Position ({0:D4},{1:D4})", (int)Input.mousePosition.x, (int)Input.mousePosition.y));
            }
            GUILayout.EndVertical();

            GUILayout.BeginVertical();
            {
                var rect = UTJ.GUILayout.Graph(new GUIContent("TEST"), list, mSlider, Color.blue, mSelect, Color.red, GUILayout.MaxWidth(400), GUILayout.Height(300));
                if (rect.Contains(Event.current.mousePosition))
                {
                    mSelect = (int)(Input.mousePosition.x - rect.x);
                }
                var rightValue = (int)(list.Count - rect.width);
                rightValue = Mathf.Max(rightValue, 0);
                mSlider = (int)GUILayout.HorizontalSlider(mSlider, 0, rightValue);

                GUILayout.Label("GrapRect(" + rect.x + "," + rect.y + "," + rect.width + "," + rect.height + ")");
            }
            GUILayout.EndVertical();
            
        }
        GUILayout.EndHorizontal();
    }
```
