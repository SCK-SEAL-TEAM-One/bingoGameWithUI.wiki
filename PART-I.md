Welcome to the bingoGameWithUI wiki!

# PART I : ใช้อะไรของภาษา GO บ้าง
## Operator
Operator คือ สัญลักษณ์ทางคณิตศาสตร์ที่ถูกนำมาใช้อย่างกว้างขวางในการคำนวณและตัดสินใจทางตรรกศาสตร์ รวมถึงการพัฒนาซอฟต์แวร์ด้วยเช่นกัน
```
| + | ใช้ในการบวกค่าตัวเลขหรือเชื่อมต่อสตริง
| - | ใช้ในการลบค่าตัวเลข
| * | ใช้ในการคูณค่าตัวเลข
| / | ใช้ในการหารค่าตัวเลข
| ^ | ใช้ในการยกกำลังตัวเลข
| % | ใช้ในการหารเอาเศษตัวเลข
```
ยกตัวอย่างเช่น
```
length := endNumber - startNumber + 1 จาก function Shuffle package bingogame
```
และสัญลักษณ์ทางตรรกศาสตร์
```
| && | มีค่าเท่ากับ AND ในทางตรรกศาสตร์ ใช้ในการเชื่อมเงือนไขเข้าด้วยกัน และจะมีผลลัพธ์เป็น true เมื่อเงื่อนไขทั้งสองที่ถูกเชื่อมกันเป็น true ทั้งคู่
| || | มีค่าเท่ากับ OR  ในทางตรรกศาสตร์ ใช้ในการเชื่อมเงือนไขเข้าด้วยกัน และจะมีผลลัพธ์เป็น true เมื่อเงื่อนไขทั้งใดเงื่อนไขหนึ่งที่ถูกเชื่อมกันเป็น true
| !  | มีค่าเท่ากับ NOT ในทางตรรกศาสตร์ ใช้ในการเปลี่ยนค่าจาก true เป็น false หรือ false เป็น true
```
ยกตัวอย่างเช่น
```
return positionX != notfound && positionY != notfound จาก function isInTicket package bingogame
```

## Variables
การประกาศตัวแปรในภาษา GO มีหลากหลายรูปแบบเนื่องจากเป็นภาษาที่ถูกคิดขึ้นมาใหม่ ทำให้การประกาศตัวแปรมีความยืดหยุ่น
โดยการประกาศตัวแปรเต็มรูปแบบเป็นดังนี้

```
var pickUpNumber int จาก method PickUpNumber package bingogame
```
นอกจากนี้ยังมีการประกาศตัวแปรอย่างย่อ ซึ่งตัวภาษา GO จะทำการกำหนดประเภทของตัวแปรให้เลยตามค่าที่ใส่เข้ามา ดังตัวอย่างนี้
```
startNumber := 1 จาก function NewNumberBox package bingogame
```
## Constants
ตัวแปร constants เป็นตัวแปรสำหรับเก็บค่าคงที่ มักจะใช้กับตัวแปรที่ถูกเรียกใช้บ่อย ๆ และไม่มีการเปลี่ยนแปลงค่า
ยกตัวอย่างเช่น
```
const notfound = -1 จาก package bingogame
```
## For
For loop เป็นตัวดำเนินการที่ทำให้เกิดการทำซ้ำของชุดคำสั่งที่อยู่ภายใน For loop
ยกตัวอย่างเช่น
```
for index := 0; index < length; index++ {
		shuffle[index] = index + startNumber
	}
จาก function Shuffle package bingogame
```
## If/Else
จะถูกใช้เมื่อต้องการเปรียบเทียบเงื่อนไข และจะทำชุดคำสั่งที่อยู่ภายในตัวมันเมื่อเงื่อนไขเป็นจริง (true)
ยกตัวอย่างเช่น
```
if p.Ticket.Grid[positionX][positionY].Status == false {
		return false
	}
จาก method Mark package bingogame
```
## Switch
เป็นคำสั่งสำหรับสร้างเงื่อนไขที่มีผลลัพธ์เป็นตัวเลือกหลายแบบ
ยกตัวอย่างเช่น
```
switch mockId {
	case 1:
		ticketDataId := []int{
			1, 17, 35, 51, 74,
			9, 21, 41, 58, 79,
			2, 23, 0, 47, 68,
			14, 29, 32, 49, 66,
			11, 30, 39, 56, 70}
		ticketDataIdIndex := 0
		for indexRow := 0; indexRow < 5; indexRow++ {
			for indexColumn := 0; indexColumn < 5; indexColumn++ {
				ticket.Grid[indexRow][indexColumn].Number = ticketDataId[ticketDataIdIndex]
				ticketDataIdIndex++
			}
		}
	case 2:
		ticketDataId := []int{
			3, 21, 39, 53, 55,
			12, 29, 32, 54, 67,
			11, 30, 0, 49, 70,
			9, 16, 41, 45, 68,
			7, 19, 44, 52, 72}
		ticketDataIdIndex := 0
		for indexRow := 0; indexRow < 5; indexRow++ {
			for indexColumn := 0; indexColumn < 5; indexColumn++ {
				ticket.Grid[indexRow][indexColumn].Number = ticketDataId[ticketDataIdIndex]
				ticketDataIdIndex++
			}
		}
จาก function MockTicketNumber package bingogame
```
## Arrays
คือ ประเภทของข้อมูลที่ถูกเก็บเป็นลำดับไว้ในตัวแปรเดียวกัน โดยสามารถอ้างอิงเลขลำดับของตัวแปร array นั้น ๆ เพื่อเข้าถึงค่าที่อยู่ภายในตัวแปร array ได้
ยกตัวอย่างเช่น
```
func MockNumberBoxForCase2() []int {
	return []int{45, 14, 41, 32, 11, 36}
}
จาก function MockNumberBoxForCase2 package bingogame
```
## Slices
ลักษณะคล้ายๆ array แต่จะไม่ต้องต้องมากำหนดขนาดแบบ array ก่อนสามารถเพิ่มค่าเข้าไปได้ทีหลัง

```
funcShuffle(startNumber,endNumber int) []int {
	length := endNumber - startNumber + 1
	shuffle := make([]int, length)
	for index := 0; index < length; index++ {
		shuffle[index] = index + startNumber
	}
	
}

จากฟังก์ชัน Shuffle package bingogame
```

## Maps
คือ ประเภทของข้อมูลที่ถูกเก็บไว้ในรูปแบบของ key กับ value โดยสามารถอ้างอิงค่า key เพื่อนำค่า value ที่ถูกผูกอยู่กับ key นั้น ๆ มาใช้ได้
ยกตัวอย่างเช่น
```
func Test_NewNumberBox_Input_75_Should_Be_Number_1_To_75(t *testing.T) {
	number := 75
	expectedlength := 75
	actualNumbers := NewNumberBox(number)

	if expectedlength != len(actualNumbers) {
		t.Errorf("expected Array Length  %v but got %v", expectedlength, len(actualNumbers))
	}

	unique := map[int]bool{}
	for index := 0; index < number; index++ {
		value := actualNumbers[index]
		if unique[value] {
			t.Errorf("expected Array is Unique")
			break
		}
		unique[value] = true
	}
}
```
## Range
คือ ช่วงของข้อมูลใดข้อมูลหนึ่ง โดยสามารถูกอ้างถึงได้ด้วยคำสั่ง range
ยกตัวอย่างเช่น
```
func (p Player) CheckNumber(number int) (int, int) {
	for rowIndex := range p.Ticket.Grid {
		for columnIndex := range p.Ticket.Grid[rowIndex] {
			if number == p.Ticket.GetGridNumber(rowIndex, columnIndex) {
				return rowIndex + 1, columnIndex + 1
			}
		}
	}
	return -1, -1
}
จากฟังก์ชัน checkNumber  โดยไล่เช็คทีละแถวใน row และ column 
```
## Functions
คือ การรวบรวมส่วนของโค้ดที่ทำงานเพื่อวัตถุประสงค์บางอย่างซ้ำ ๆ กันเอาไว้ เพื่อให้สามารถเรียกใช้ซ้ำได้โดยไม่ต้องสร้างขึ้นมาซ้ำ ๆ
ยกตัวอย่างเช่น
```
func NewNumberBox(endNumber int) []int {
	startNumber := 1
	return Shuffle(startNumber, endNumber)
}
```
## Multiple Return Values
คือ การคืนค่ากลับมามากกว่า 1 ค่าพร้อมกัน
ยกตัวอย่างเช่น
```
func (p Player) CheckNumber(number int) (int, int) {
	for rowIndex := range p.Ticket.Grid {
		for columnIndex := range p.Ticket.Grid[rowIndex] {
			if number == p.Ticket.GetGridNumber(rowIndex, columnIndex) {
				return rowIndex + 1, columnIndex + 1
			}
		}
	}
	return -1, -1
}
```
จากฟังก์ชัน CheckNumber ข้างต้น (ในไฟล์ player.go) เป็นการเช็คตัวเลขใน Ticket ของผู้เล่นว่ามีตัวเลขตรงตามที่สุ่มได้หรือไม่
ถ้ามีจะ Return ตำแหน่งของเลขที่พบเป็น Row และ Column หรือ ถ้าไม่พบจะ Return -1,-1 เหตุผลที่ใช้ -1 เนื่องจาก Array จะเริ่มที่
Index 0 ซึ่ง -1 จะแทนค่าที่ไม่อยู่ใน Array

## Pointers
คือ การอ้างถึง Address ใน Memory ยกตัวอย่างเช่น
```
func main() {
	api := apiPackage.Api{GameService: &service.GameService{}}
	http.HandleFunc("/bingo/start", api.StartGameHandler)
	http.HandleFunc("/bingo/info", api.GetPlayersInfoHandler)
	http.HandleFunc("/bingo/play", api.PlayHandler)
	http.HandleFunc("/bingo/ticket/change", api.ChangeTicketHandler)
	fs := http.FileServer(http.Dir("./public"))
	http.Handle("/bingogame/", http.StripPrefix("/bingogame/", fs))

	log.Fatal(http.ListenAndServe(":3000", nil))
}
```
จากฟังก์ชั่น Main ข้างต้น (ในไฟล์ main.go) มีการใช้ pointer &service.GameService{} โดยใช้ & นำหน้าตัวแปร service.GameService{} เพื่อ Assign ค่าให้กับ Struct GameService ผ่านการระบุ Address ใน Memory
## Structs
คือ ชนิดข้อมูลที่เรากำหนดได้เอง ยกตัวอย่างเช่น
```
type Ticket struct {
	SizeX int       `json:"sizeX"`
	SizeY int       `json:"sizeY"`
	Grid  [][]State `json:"grid"`
}
```
จาก Struct ข้างต้น (ในไฟล์ model.go) กำหนด Struct ชื่อว่า Ticket และมี Field ทั้งหมด 3 Field และมีการกำหนด Type ให้แต่ละ Field
## Methods
ภาษา Go ไม่มีการสร้าง class แต่สามารถสร้าง ​​Method ให้ชนิดตัวแปรได้  Method ก็คือฟังก์ชั่นที่มี receiver ซึ่งเป็น argument แบบพิเศษ ซึ่ง receiver ตัวนี้จะปรากฎอยู่ระหว่าง func และชื่อ Method ยกตัวอย่างเช่น
```
type Game struct {
	Players       []Player `json:"players"`
	NumberBox     []int    `json:"numberBox"`
	HistoryPickUp []int    `json:"historyPickUp"`
}
func (g *Game) PickUpNumber() int {
	var pickUpNumber int
	pickUpNumber, g.NumberBox = g.NumberBox[0], g.NumberBox[1:]
	g.HistoryPickUp = append(g.HistoryPickUp, pickUpNumber)
	return pickUpNumber
}
```
จากฟังก์ชัน PickUpNumber จะมีการกำหนด receiver เป็น  func (g *Game) PickUpNumber() int {...} ซึ่ง (g *Game) เป็น Struct ของ Game และมีการ Set ค่าให้กับ Struct เช่น g.NumberBox = g.NumberBox[0], g.NumberBox[1:] เป็นการ Set ค่าให้กับ Field NumberBox

## Interfaces
คือ การจัดกลุ่มพฤติกรรม (Action) ที่เกี่ยวข้องกันหรือประเภทเดียวกันเอาไว้ด้วยกัน ยกตัวอย่าง
```
type Service interface {
	NewGame(playerOneName, playerTwoName string) error
	GetPlayerInfo() PlayerInfoResponse
	PlayGame() bingogame.PlayResponse
	ChangeTicket(playerName string) bingogame.Player
}
```
จาก interface Service ข้างต้น จะเก็บพฤติกรรมที่เกี่ยวข้องกับเกมส์ Bingo ทั้งหมดได้แก่ NewGame(เริ่มเกมส์) GetPlayerInfo(ดึงข้อมูลรายละเอียดผู้เล่น) PlayGame(เล่นเกมส์) ChangeTicket(การเปลี่ยน Ticket)

## Errors
```
if expectedlength != len(actualNumbers) {
		t.Errorf("expected Array Length  %v but got %v", expectedlength, len(actualNumbers))
	}
จาก Test_NewNumberBox_Input_75_Should_Be_Number_1_To_75 package bingogame_test
```
## JSON
คือ Java Script Object Notation เป็นวิธีการที่ทำให้ JavaScript แลกเปลี่ยนข้อมูลกับ Server ได้ 
```
err := json.NewDecoder(request.Body).Decode(&request)
จาก method StartGameHandler package api
```
## Epoch
คือ การนำตัวเลขของเวลามาใช้งานเช่น seconds, milliseconds และ nanoseconds ของ Unix
```
for index := len(shuffle) - 1; index > 0; index-- {
		secondsSince1970 := time.Now().UTC().UnixNano()
		rand.Seed(secondsSince1970)
		randomIndex := rand.Intn(index + 1)
		shuffle[index], shuffle[randomIndex] = shuffle[randomIndex], shuffle[index]
	}
จากฟังก์ชัน Shuffle package bingogame
```
## Random Numbers
คือ pseudorandom number generator (PRNG)หรือที่รู้จักกันคือ deterministic random bit generator (DRBG) 
ที่ว่าเป็นการสุ่มแบบเทียมคือ เป็นการสุ่มแบบมีลำดับ
```
for index := len(shuffle) - 1; index > 0; index-- {
		secondsSince1970 := time.Now().UTC().UnixNano()
		rand.Seed(secondsSince1970)
		randomIndex := rand.Intn(index + 1)
		shuffle[index], shuffle[randomIndex] = shuffle[randomIndex], shuffle[index]
	}
จากฟังก์ชัน Shuffle package bingogame
```
## Number Parsing
คือการแปลง Data type ของตัวเลข เช่น จาก string ไปเป็น integer หรือ floating point
```
if expectedlength != len(actualNumbers)
จาก Test_NewNumberBox_Input_75_Should_Be_Number_1_To_75 package bingogame_test
```
## Net/http
คือ package ของ Go ที่ใช้ในการสร้าง Web Server ยกตัวอย่างเช่น
```
func main() {
	api := apiPackage.Api{GameService: &service.GameService{}}
	http.HandleFunc("/bingo/start", api.StartGameHandler)
	http.HandleFunc("/bingo/info", api.GetPlayersInfoHandler)
	http.HandleFunc("/bingo/play", api.PlayHandler)
	http.HandleFunc("/bingo/ticket/change", api.ChangeTicketHandler)
	fs := http.FileServer(http.Dir("./public"))
	http.Handle("/bingogame/", http.StripPrefix("/bingogame/", fs))

	log.Fatal(http.ListenAndServe(":3000", nil))
}
```
จากฟังก์ชั่น main มีการเรียกใช้ฟังก์ชั่น HandleFunc ใน package net/http สำหรับทำ Router 


## Append 
คือ การเพิ่ม data ใหม่ไว้ที่ท้ายของ Slice
```
func (gs *GameService) NewGame(playerNames []string) error {
	allPlayer := []bingogame.Player{}
	for _, playerName := range playerNames {
		ticket := bingogame.NewTicket(numberOfGrid)
		ticket = bingogame.GenerateTicketNumber(ticket)
		player := bingogame.NewPlayer(playerName, ticket)
		allPlayer = append(allPlayer, player)
	}
	numberBox := bingogame.NewNumberBox(numberInBox)
	gs.Game = bingogame.NewGame(allPlayer, numberBox)
	return nil
}
```

## strings.Join


คือ จะเป็นการเพิ่มค่า single string เข้าไประหว่าง element 
```
func (g *Game) Play() PlayResponse {
	winners := []string{}
	playResponse := PlayResponse{}
	pickupNumber := g.PickUpNumber()
	playResponse.Number = pickupNumber

	for index, _ := range g.Players {
		positionX, positionY := g.Players[index].CheckNumber(pickupNumber)
		if isInTicket(positionX, positionY) {
			g.Players[index].Mark(positionX, positionY)
			if g.Players[index].GetBingo(positionX, positionY) {
				winners = append(winners, g.Players[index].Name)
			}
		}
	}
	playResponse.Winner = strings.Join(winners, ", ")
	return playResponse
}

จะแทรก "," เข้าไประหว่างผู้ชนะ
```








