After successfully connected to the laser we get LE_System_sigDeviceError | Laser: Device not responding | when we access the laser!

**Laser was in auto mode**

    2023-02-06 | 09:21:01,291 | DEBUG | LighterWrapper.Laser.Connect | Trying to create an LaserAxApp instance |   
    2023-02-06 | 09:21:01,546 | DEBUG | LighterWrapper.Laser.Connect | LaserAxApp instance created! |   
    2023-02-06 | 09:21:01,624 | DEBUG | LighterWrapper.Laser.Connect | Connecting to a remote laser at 192.168.1.4 |   
    2023-02-06 | 09:21:01,624 | TRACE | LighterWrapper.Laser.Connect | Before connectToDevice |   
    2023-02-06 | 09:21:01,624 | TRACE | LighterWrapper.Laser.Connect | After connectToDevice |   
    2023-02-06 | 09:21:01,640 | TRACE | LighterWrapper.Laser.SetLaserReady | SetLaserReady |   
    2023-02-06 | 09:21:01,718 | TRACE | LighterWrapper.Laser.SetIOMatrixAllPass | SetIOMatrixAllPass |  
    2023-02-06 | 09:21:01,718 | DEBUG | LighterWrapper.Laser.LE_System_sigDeviceConnected | Laser: Connected to device |  
    2023-02-06 | 09:21:01,718 | DEBUG | LighterWrapper.Laser.SetPort | setPort - MASK_MATRIXALLPASS - 4096 - 4096 |  
    2023-02-06 | 09:21:01,937 | DEBUG | LighterWrapper.Laser.SetPort | SetPort returned: False |  
    2023-02-06 | 09:21:02,017 | DEBUG | LighterWrapper.Laser.LE_System_sigDeviceError | Laser: Device not responding |  
    2023-02-06 | 09:21:02,017 | DEBUG | LighterWrapper.Laser.LE_System_sigDeviceError | Laser: Device not responding |  
    2023-02-06 | 09:21:02,031 | DEBUG | LighterWrapper.Laser.LE_System_sigDeviceError | Laser: Device not responding |  
    2023-02-06 | 09:21:02,031 | DEBUG | LighterWrapper.Laser.LE_System_sigDeviceError | Laser: Device not responding |  
    2023-02-06 | 09:21:16,708 | TRACE | DCMarker.MainWindowsViewModel.DoResetZAxisCommand | Start of Rest Z Axis |  
    2023-02-06 | 09:21:16,708 | TRACE | LighterWrapper.Laser.ResetZAxis | ResetZAxis |  
    2023-02-06 | 09:21:16,724 | ERROR | LighterWrapper.Laser.ResetZAxis | Reset Z Axis failed! |  
    2023-02-06 | 09:21:16,741 | DEBUG | LighterWrapper.Laser.LE_System_sigDeviceError | Laser: Device not responding |  
    2023-02-06 | 09:22:50,109 | DEBUG | LighterWrapper.Laser.SetPort | setPort - MASK_READYFORPOS - 2 - 4098 |  
    2023-02-06 | 09:22:50,125 | DEBUG | LighterWrapper.Laser.LE_System_sigDeviceError | Laser: Device not responding |  
    2023-02-06 | 09:22:50,328 | DEBUG | LighterWrapper.Laser.SetPort | SetPort returned: False |  
    2023-02-06 | 09:22:50,343 | DEBUG | LighterWrapper.Laser.LE_System_sigDeviceError | Laser: Device not responding |  
    2023-02-06 | 09:22:50,343 | DEBUG | LighterWrapper.Laser.UpdateTOnumber | TO-number: 150081 is updated! |  
    2023-02-06 | 09:23:16,112 | DEBUG | LighterWrapper.Laser.SetPort | setPort - MASK_READYFORPOS - 2 - 4098 |  
    2023-02-06 | 09:23:16,126 | DEBUG | LighterWrapper.Laser.LE_System_sigDeviceError | Laser: Device not responding |  
    2023-02-06 | 09:23:16,329 | DEBUG | LighterWrapper.Laser.SetPort | SetPort returned: False |  
    2023-02-06 | 09:23:16,329 | DEBUG | LighterWrapper.Laser.UpdateTOnumber | TO-number: 150081 is updated! |  
    2023-02-06 | 09:23:16,345 | DEBUG | LighterWrapper.Laser.LE_System_sigDeviceError | Laser: Device not responding |`
