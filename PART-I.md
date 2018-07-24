Welcome to the bingoGameWithUI wiki!

# PART I : ใช้อะไรของภาษา GO บ้าง
## Fmt
## Values
## Variables
## Constants
ตัวแปร constants เป็นค่าคงที่ ซึ่งใช้ใน package bingogame ไฟล์ game.go
```
const notfound = -1 
```
* For
* If/Else
* Switch
## Arrays
```
[]int{45, 14, 41, 32, 11, 36}
```
* Slices
* Maps
* Range
* Functions
func NewNumberBox(endNumber int) []int {
	startNumber := 1
	return Shuffle(startNumber, endNumber)
}
* Multiple Return Values
* Pointers
* Structs
type StartGameRequest struct {
	PlayerOne string `json:"playerOne"`
	PlayerTwo string `json:"playerTwo"`
}
* Methods
* Interfaces
* Errors
* String Formatting
* JSON
* Epoch
* Random Numbers
* Number Parsing
* Net/http
func (a *Api) PlayHandler(writer http.ResponseWriter, request *http.Request) {
	playResponse := a.GameService.PlayGame()
	playJson, _ := json.Marshal(playResponse)
	writer.Write(playJson)
}








