Graphics3D 640,480, 32, 1



;###################################################################################################################

Global sound1=LoadSound("audio\nautilus_ambiance.wav")
LoopSound sound1
Global channel1=PlaySound(sound1)

Global sound2=LoadSound("audio\nautilus_pont.wav")
LoopSound sound2
Global channel2=PlaySound(sound2)

Global sound3=LoadSound("audio\hublot_ambiance.wav")
LoopSound sound3
Global channel3=PlaySound(sound3)

Global sound4=LoadSound("audio\sousleau.wav")
LoopSound sound4
Global channel4=PlaySound(sound4)

Global sound5=LoadSound("audio\respiration.wav")
LoopSound sound5
Global channel5=PlaySound(sound5)


PauseChannel channel2
PauseChannel channel3
PauseChannel channel4
PauseChannel channel5


;Load fonts to a file handle variables 
Global fntArial=LoadFont("Arial",20,True,False,False) 


; Water
Global watermesh=LoadMesh("20x20mesh.3ds")  
RotateMesh watermesh,90,0,0 
RotateEntity watermesh,-90,0,0
ScaleEntity watermesh,20,20,20  ; ????? ???? 10, 10, 10
PositionEntity watermesh, 0,160,0 ; ??????? ??????????? ???? (????? ?????? 50 ???? ????? 15)

Global watertexture=LoadAnimTexture("image\wateranim.jpg",256,124,124,0,25)
EntityTexture watermesh,watertexture,0,1
ScaleTexture watertexture,.01,.01
EntityShininess watermesh,0.2
EntityAlpha watermesh, 0.5
EntityFX watermesh, 16

surface=GetSurface(watermesh,1)

VertexCount=CountVertices(surface)

Type Vertices
	Field x#
	Field y#
	Field z#
End Type

Dim Vertex.Vertices(VertexCount)


For A=0 To VertexCount-1
  Vertex(a) = New Vertices
  Vertex(a)\x#=VertexX#(surface,a)
  Vertex(a)\y#=VertexY#(surface,a)
  Vertex(a)\z#=VertexZ#(surface,a)
Next


;###################################################################################################################


background = LoadImage ("image\management.png")


While Not KeyDown( 1 )

    If KeyDown( 2 ) background = LoadImage ("image\wheelhouse.png")
    If KeyDown( 3 ) background = LoadImage ("image\captains_cabin.png")
    If KeyDown( 4 ) background = LoadImage ("image\library.png")
    If KeyDown( 5 ) background = LoadImage ("image\dining_room.png")
    If KeyDown( 6 )  background = LoadImage ("image\sailors_quarters.png")
    If KeyDown( 7 )  background = LoadImage ("image\engine_room.png")
    If KeyDown( 8 )  background = LoadImage ("image\arsenal.png")

    If KeyDown( 15 ) background = LoadImage ("image\management.png")

    If KeyDown( 19 ) nautilus_d()
    If KeyDown( 33 ) nautilus_q()


    PauseChannel channel2
    PauseChannel channel3
    ResumeChannel channel1


    UpdateWorld 
    RenderWorld

    Cls() ;????????? ????? ??? ????? ???????? 2d

        SetBuffer BackBuffer()

     DrawImage background, 0,0

     Flip

Wend

End



Function nautilus_d()

    lWire = False

    nautilus_x = 50

    nautilus_y = 147

    nautilus_z = 3



    nautilus = LoadMesh("nautilus3d\nautilus.B3D")
    nautilus_tex1 = LoadTexture( "nautilus3d\body.png" )
    nautilus_tex2 = LoadTexture( "nautilus3d\blades.png" )
    nautilus_tex3 = LoadTexture( "nautilus3d\entrance.png" )


    ScaleEntity nautilus, 0.6, 0.6, 0.6
    PositionEntity nautilus, nautilus_x, nautilus_y, nautilus_z;nautilus,50,120,3
    EntityFX nautilus, 16+1


    camera=CreateCamera(nautilus)
    PositionEntity camera,2,1,2


    light=CreateLight(1)
    RotateEntity light,90,0,0

    ; Water
    watermesh=LoadMesh("20x20mesh.3ds")  
    RotateMesh watermesh,90,0,0 
    RotateEntity watermesh,-90,0,0
    ScaleEntity watermesh,20,20,20  ; ????? ???? 10, 10, 10
    PositionEntity watermesh, 0,160,0 ; ??????? ??????????? ???? (????? ?????? 50 ???? ????? 15)

    watertexture=LoadAnimTexture("image\wateranim.jpg",256,124,124,0,25)
    EntityTexture watermesh,watertexture,0,1
    ScaleTexture watertexture,.01,.01
    EntityShininess watermesh,0.2
    EntityAlpha watermesh, 0.5
    EntityFX watermesh, 16

    waterflow# = 10
    wavesize# = 0.05

    surface=GetSurface(watermesh,1)

    VertexCount=CountVertices(surface)


    Dim Vertex.Vertices(VertexCount)


    For A=0 To VertexCount-1
      Vertex(a) = New Vertices
      Vertex(a)\x#=VertexX#(surface,a)
      Vertex(a)\y#=VertexY#(surface,a)
      Vertex(a)\z#=VertexZ#(surface,a)
    Next


    terrain=LoadTerrain( "image\map3.bmp" )


    TerrainDetail terrain,4000,True

    ScaleEntity terrain,1,20,1 


    grass_tex=LoadTexture( "image\ground3.bmp" )
    EntityTexture terrain,grass_tex,0,1
    ScaleTexture grass_tex, 10,10


    PositionEntity terrain, -400, 0, -400

    TurnEntity camera, 0, -90, 0


    While Not KeyDown( 15 ) 

        PauseChannel channel1


        If KeyDown( 205 )=True Then TurnEntity camera,0,-2,0
        If KeyDown( 203 )=True Then TurnEntity camera,0,2,0
        If KeyDown( 208 )=True Then MoveEntity camera,0,0,-2
        If KeyDown( 200 )=True Then MoveEntity camera,0,0,2


        If KeyDown( 32 )=True Then TurnEntity nautilus,0,-0.08,0
        If KeyDown( 30 )=True Then TurnEntity nautilus,0,0.08,0
        If KeyDown( 31 )=True Then MoveEntity nautilus,-0.8,0,0
        If KeyDown( 17 )=True Then MoveEntity nautilus,0.8,0,0
        If KeyDown( 57 )=True Then MoveEntity nautilus,0,0.2,0
        If KeyDown( 29 )=True Then MoveEntity nautilus,0,-0.2,0


        WireFrame lWire
        x#=-250;EntityX(camera)
        y#=110;EntityY(camera)
        z#=EntityZ(camera)

        nx = EntityX(nautilus)
        ny = EntityY(nautilus)
        nz = EntityZ(nautilus)

        If ny >= 148
            MoveEntity nautilus,0,-0.2,0
        EndIf


        If ny <= 38
           MoveEntity nautilus,0,0.2,0
        EndIf


        If ny <= 93

            CameraClsColor camera, 0, 0, 20
            CameraFogMode camera, 1
            CameraFogRange Camera,300, 600

            LightColor light, 255, 255, 255

            PauseChannel channel2
            ResumeChannel channel3
        Else

            CameraClsColor camera, 95, 214, 250
            CameraFogMode camera, 0
            LightColor light, 255, 255, 255

            PauseChannel channel3
            ResumeChannel channel2

       

        EndIf


        terra_y#=TerrainY(terrain,x#,y#,z#)+5

        PositionEntity camera,x#,y#,z#

        wd=wd+1
        If wd=4
        EntityTexture watermesh,watertexture,frame,1
        frame=frame+1
        If frame=22 Then frame=0
        wd=0
        EndIf

        UpdateWater()

        RenderWorld



        SetFont fntArial 
                Text 0, 0, "Tab - return."
        ;Text 0,0,"x = " + Str(nx)
        ;Text 0,10,"y = " + Str(ny)
        ;Text 0,20,"z = " + Str(nz)

        Flip

    Wend

        ClearWorld() 

    watermesh=LoadMesh("20x20mesh.3ds")
    watertexture=LoadAnimTexture("image\wateranim.jpg",256,124,124,0,25)


    PauseChannel channel2
    PauseChannel channel3

    ResumeChannel channel1

End Function

Function nautilus_q()


    PauseChannel channel1


    ResumeChannel channel4
    ResumeChannel channel5

    SpeechVolume# = 0.8
    iWindVolume# = 0.4

    ChannelVolume channel4, SpeechVolume#
    ChannelVolume channel5, iWindVolume#

    diver = LoadImage ("image\diver.png")

    lWire = False

    campitch# = None

    camyaw# = None

    mvx# = None

    mvy# = None

    mvz# = None

    player=CreateSphere()

    TurnEntity player,0,0,50
    EntityRadius player, 2

    camera=CreateCamera(player)


    light=CreateLight(1)
    RotateEntity light,90,0,0

    ; Water
    watermesh=LoadMesh("20x20mesh.3ds")  
    RotateMesh watermesh,90,0,0 
    RotateEntity watermesh,-90,0,0
    ScaleEntity watermesh,20,20,20  ; ????? ???? 10, 10, 10
    PositionEntity watermesh, 0,160,0 ; ??????? ??????????? ???? (????? ?????? 50 ???? ????? 15)

    watertexture=LoadAnimTexture("image\wateranim.jpg",256,124,124,0,25)
    EntityTexture watermesh,watertexture,0,1
    ScaleTexture watertexture,.01,.01
    EntityShininess watermesh,0.2
    EntityAlpha watermesh, 0.5
    EntityFX watermesh, 16

    waterflow# = 10
    wavesize# = 0.05

    surface=GetSurface(watermesh,1)

    VertexCount=CountVertices(surface)

    Dim Vertex.Vertices(VertexCount)

    For A=0 To VertexCount-1
        Vertex(a) = New Vertices
        Vertex(a)\x#=VertexX#(surface,a)
        Vertex(a)\y#=VertexY#(surface,a)
        Vertex(a)\z#=VertexZ#(surface,a)
    Next

    CameraClsColor camera, 0, 0, 20
    CameraFogMode camera, 1
    CameraFogRange Camera,0,255
    LightColor light, 0, 255, 255

    terrain=LoadTerrain( "image\map3.bmp" )


    TerrainDetail terrain,4000,True


    ScaleEntity terrain,1,20,1 

    PositionEntity terrain, -400, 0, -400

    grass_tex=LoadTexture( "image\ground3.bmp" )
    EntityTexture terrain,grass_tex,0,1
    ScaleTexture grass_tex, 10,10



    nautilus = LoadMesh("nautilus3d\nautilus.B3D")
    nautilus_tex1 = LoadTexture( "nautilus3d\body.png" )
    nautilus_tex2 = LoadTexture( "nautilus3d\blades.png" )
    nautilus_tex3 = LoadTexture( "nautilus3d\entrance.png" )
    ScaleEntity nautilus, 2, 2, 2 ;0.08, 0.08, 0.08
    PositionEntity nautilus,50,50,3
    EntityFX nautilus, 16+1


    EntityType terrain, 1
    EntityType player, 2
    EntityType nautilus, 3

    Collisions 2, 1, 2, 3



    While Not KeyDown( 15 )

       ;здесь используется двойная буферизация

               SetBuffer BackBuffer()

               mxspd#=MouseXSpeed()*0.2
               myspd#=MouseYSpeed()*0.2

               MoveMouse GraphicsWidth()/2,GraphicsHeight()/2

               campitch=campitch+myspd
               If campitch<-89 Then campitch=-89
               If campitch>89 Then campitch=89
               RotateEntity player,campitch,EntityYaw(player)-mxspd,0


               If KeyDown( 30 )=True Then mvx=mvx-0.015
               If KeyDown( 32 )=True Then mvx=mvx+0.015
               If KeyDown( 17 )=True Then mvz=mvz+0.015
               If KeyDown( 31 )=True Then mvz=mvz-0.015
               If KeyDown( 57 ) = True Then mvy=mvy+0.5 


               mvy=mvy-0.1
               If EntityCollided(player,2)
                   mvy=mvy+0.1
               EndIf

               mvx=mvx/1.2
               mvy=mvy/1.2
               mvz=mvz/1.2
               MoveEntity player,mvx,0,mvz
               TranslateEntity player,0,mvy,0


               x#=EntityX(player)
               y#=EntityY(player)
               z#=EntityZ(player)

               terra_y#=TerrainY(terrain,x#,y#,z#)+5

               PositionEntity player,x#,terra_y#,z#

               wd=wd+1
               If wd=4
               EntityTexture watermesh,watertexture,frame,1
               frame=frame+1
               If frame=22 Then frame=0
               wd=0
               EndIf



              If EntityCollided(player, 1) 
                  mvy = 0 
              EndIf


              UpdateWater()
              UpdateWorld
              RenderWorld

              DrawImage diver, 0,0


       SetFont fntArial 
              Text 0, 0, "Tab - return."


              ;Text 0,10, "mvx = " + Str(mvx)
              ;Text 0,20, "mvy = " + Str(mvy)
              ;Text 0,30, "mvz = " + Str(mvz)
              Flip

              ;здесь используется двойная буферизация
              SetBuffer BackBuffer()

              SetBuffer FrontBuffer()

    Wend

    ClearWorld() 

    watermesh=LoadMesh("20x20mesh.3ds")
    watertexture=LoadAnimTexture("image\wateranim.jpg",256,124,124,0,25)

    PauseChannel channel4
    PauseChannel channel5

    ResumeChannel channel1

End Function


Function UpdateWater()
For a=0 To VertexCount-1 
Freq#=MilliSecs()/waterflow
   Vertex(a)\z#=Sin(freq+Vertex(a)\x#*300+Vertex(a)\y#*400)*wavesize
   VertexCoords surface,a,Vertex(a)\x#,Vertex(a)\y#,Vertex(a)\z#
Next

UpdateNormals watermesh

End Function