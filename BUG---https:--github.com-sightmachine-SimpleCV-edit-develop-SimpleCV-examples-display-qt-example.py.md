olá boa Tarde, gostaria de relatar um bug, o algoritmo : https://github.com/sightmachine/SimpleCV/edit/develop/SimpleCV/examples/display/qt-example.py

a linha:

ipl_image.dl().circle((150, 75), 50, Color.RED, filled = True)

não funcionará, usando pyqt, a menos que, se faça.

     ipl_image+=ipl_image.applyLayers()

ficando assim:
`
`def show_frame(self):
        ipl_image = self.webcam.getImage()
        ipl_image.dl().circle((150, 75), 50, Color.RED, filled = True)
        ipl_image+=ipl_image.applyLayers()
        data = ipl_image.getBitmap().tostring()
        image = QtGui.QImage(data, ipl_image.width, ipl_image.height, 3 * ipl_image.width, QtGui.QImage.Format_RGB888)
        pixmap = QtGui.QPixmap()
        pixmap.convertFromImage(image.rgbSwapped())
        self.MainWindow.label.setPixmap(pixmap)